# Host and network observability

Keep both [syslog Services](victoria-metrics/app/service.yaml) in the Cilium
pool outside DHCP. Each plaintext feed has its own source allowlist.

| Sender        | Destination           | Allowed source            |
| ------------- | --------------------- | ------------------------- |
| TrueNAS       | TCP `10.1.1.103:5140` | `10.1.1.15`               |
| UniFi Network | UDP `10.1.1.104:5141` | `10.1.0.0/24`, `10.1.1.1` |

The gateway sends from its Servers interface, `10.1.1.1`. Switches and APs send
their own device logs directly from the Base network, `10.1.0.0/24`.

## Rollout

1. Allow Flux to reconcile the VictoriaMetrics stack and the Talos relay first. Check
   `kubectl -n observability rollout status daemonset/talos-logs-relay`.
   The relay listens on each node's loopback port 6050 and buffers up to
   256 MiB on the host while VictoriaLogs is unavailable.
2. Apply the [Talos configuration](../../../talos/cluster.yaml.j2) one node
   at a time. Check the first node's kernel and service messages before
   proceeding. To retire the relay, remove the Talos destinations first.
3. Set the TrueNAS remote syslog destination to `10.1.1.103:5140` over TCP.
   Confirm a new message arrives with the NAS hostname. The syslog listener
   uses Europe/Oslo for timestamps without a timezone.

## UniFi SIEM export

After Flux reconciles, check that the Service has the expected IP and a ready
VLSingle endpoint on UDP 5141.

```sh
kubectl -n observability get service victoria-logs-unifi
kubectl -n observability get endpointslice -l kubernetes.io/service-name=victoria-logs-unifi
```

In UniFi Network, open **Integration → System Logging / SIEM**, select
**SIEM Server** and send CEF events to `10.1.1.104` on UDP port `5141`.
Start with security, system, administrator and device events. Leave full
traffic logging off. Anyone with Grafana viewer access can read the events,
including client and administrator identifiers.

Send a test event or sign in again. In Grafana Explore, query
`_time:10m cef.device_vendor:="Ubiquiti" | stats by (cef.name) count()`
against `victoria-logs`. If no events arrive, check the sender's source IP
against the Service allowlist and verify UDP delivery. The NAS shipping
alert excludes CEF events because UniFi can be quiet for long periods.

## Log storage

The [VictoriaMetrics stack](victoria-metrics/README.md) runs VLSingle
and one VLAgent per node. Use the same Grafana datasource for live and
historical logs. VLSingle retains up to one year of logs with a 45 GiB
storage limit.

## Verification

In [Grafana Explore](https://grafana.rodent.cc/explore), select `victoria-logs`.
The existing anonymous Grafana viewer can query this source. Check that
`_time:5m kubernetes.pod_name:* | stats by (kubernetes.pod_node_name) count()`
returns fresh logs from every node. Check the other inputs with these filters.

| Source         | Query                            |
| -------------- | -------------------------------- |
| Talos services | `node:="node-1" talos-service:*` |
| Kernel         | `node:="node-1" facility:*`      |
| TrueNAS        | `hostname:="atlas"`              |

If TrueNAS logs stop, check that the syslog Service still has IP `10.1.1.103`
and its ready endpoint matches the VLSingle pod IP. Verify a fresh message
from `atlas` after reconnecting.

```sh
kubectl -n observability get service victoria-logs-syslog
kubectl -n observability get endpointslice -l kubernetes.io/service-name=victoria-logs-syslog
kubectl -n observability get pods -l app.kubernetes.io/name=vlsingle -o wide
```

Check the DRM dashboard on the three GPU nodes during a Silo transcode.
Use [Hubble](https://hubble.rodent.cc) for recent flows and the Hubble
Grafana dashboards for historical flow, drop, TCP and ICMP metrics.
VMAlert rules cover receive errors and link changes on physical
interfaces, plus stalled or dropped Talos log delivery.

## NAS and LAN checks

In Grafana Explore, check `node_zfs_zpool_state{instance="tank.internal:9100",state="online"}`.
Expect a value of 1 for each of `boot-pool`, `cauldron` and `tank`. Update
[`ZfsPoolMetricsMissing`](victoria-metrics/app/prometheusrule.yaml) when changing
the pool inventory. The exporter reports dataset filesystem sizes, which
do not measure total pool capacity.

`NasBootPoolLowSpace` warns when the boot pool has less than 15 GiB free. Remove
old boot environments in TrueNAS under **System → Boot**, but keep the active one.

Check `probe_success{service="blackbox-exporter-lan"}` for the NAS
[ICMP, NFS and S3 probes](blackbox-exporter/lan/probes.yaml).

Gatus checks HTTPS availability for Grafana, VictoriaMetrics, Atuin and
Pocket ID discovery in the [services group](gatus-sidecar/app/resources/config.yaml).
The internal group checks for public DNS exposure. Home Assistant already
has an availability check in the external group.

## UniFi SNMPv3 collection

Before merging, reserve the five management addresses in the
[exporter targets](snmp-exporter/app/helmrelease.yaml). Allow UDP 161 from
the cluster's monitoring egress addresses to those devices, including the
gateway's LAN address. Check which source addresses reach UniFi after NAT.

Create the `snmp-exporter` item in 1Password with `SNMP_USERNAME` and
`SNMP_PASSWORD`. Enable only SNMPv3 in UniFi Network under CyberSecure →
Traffic Logging and use the same credentials. The exporter uses UniFi's
single password for both SHA authentication and AES privacy.

After Flux reconciles, check the ExternalSecret and Deployment.

```sh
kubectl -n observability get externalsecret snmp-exporter
kubectl -n observability rollout status deployment/snmp-exporter
```

In Grafana Explore, use `prometheus` to check that all five device targets are up and run
`count by (target, instance) (ifHCInOctets{service="snmp-exporter"})`.
Expect one result per device. Inspect missing devices for scrape errors or
unsupported counters. The exporter's own metrics endpoint can stay healthy
even when device polling fails.
Update the expected device count in
[`UniFiDeviceMetricsMissing`](snmp-exporter/app/prometheusrule.yaml) when
adding or removing targets.

After rotating credentials, wait for the ExternalSecret to sync and run
`kubectl -n observability rollout restart deployment/snmp-exporter` to
reload the mounted credentials.
