# Host and network observability

Keep both [syslog Services](victoria-metrics/app/service.yaml) in the Cilium
pool outside DHCP. Each plaintext feed has its own source allowlist.

| Sender        | Destination           | Allowed source            |
| ------------- | --------------------- | ------------------------- |
| TrueNAS       | TCP `10.1.1.103:5140` | `10.1.1.15`               |
| UniFi Network | UDP `10.1.1.104:5141` | `10.1.0.0/24`, `10.1.1.1` |

The gateway sends from its Servers interface, `10.1.1.1`. Switches and APs send
their own device logs directly from the Base network, `10.1.0.0/24`.

The NAS, SNMP and UniFi feeds also depend on
[firewall policies and a NAS route](../../../docs/external-dependencies.md) outside
this repository.

## Talos and NAS logs

[Talos](../../../talos/cluster.yaml.j2) sends kernel and service logs to a relay on
each node's loopback port 6050. The relay buffers up to 256 MiB on the host while
VictoriaLogs is unavailable. When changing the log destinations, apply the Talos
configuration one node at a time and check the first node's messages before
proceeding. To retire the relay, remove the Talos destinations first.

TrueNAS sends remote syslog to `10.1.1.103:5140` over TCP. The syslog listener uses
Europe/Oslo for timestamps without a timezone.

## UniFi SIEM export

The Service should have the expected IP and a ready VLSingle endpoint on UDP 5141.

```sh
kubectl -n observability get service victoria-logs-unifi
kubectl -n observability get endpointslice -l kubernetes.io/service-name=victoria-logs-unifi
```

In UniFi Network, **Integration → System Logging / SIEM** has **SIEM Server**
selected and sends CEF events to `10.1.1.104` on UDP port `5141`. Leave full
traffic logging off. The events include client and administrator identifiers.
Anyone who can sign in to Grafana or reach `vlogs.rodent.cc` on the internal
gateway can read them.

Send a test event or sign in again. In Grafana Explore, query
`_time:10m cef.device_vendor:="Ubiquiti" | stats by (cef.name) count()`
against `victoria-logs`. If no events arrive, check the sender's source IP
against the Service allowlist and verify UDP delivery.

The [syslog alerts](victoria-metrics/app/vmrule.yaml) exclude CEF events and
require logs in at least 12 distinct hours across the silence window and the
preceding week. UniFi switches (hostnames starting with `US-` or `USW`) can
go hours without an event, so they alert after 24 hours of silence. Other
hosts alert after roughly 2–3 hours.

## Log storage

The [VictoriaMetrics stack](victoria-metrics/README.md) runs VLSingle
and one VLAgent per node. Use the same Grafana datasource for live and
historical logs. VLSingle retains up to one year of logs with a 45 GiB
storage limit.

## Verification

Sign in to [Grafana Explore](https://grafana.rodent.cc/explore) and select
`victoria-logs`. Check that
`_time:5m kubernetes.pod_name:* | stats by (kubernetes.pod_node_name) count()`
returns fresh logs from every node. Check the other inputs with these filters.

| Source         | Query                            |
| -------------- | -------------------------------- |
| Talos services | `node:="node-1" talos-service:*` |
| Kernel         | `node:="node-1" facility:*`      |
| TrueNAS        | `hostname:="atlas"`              |

If TrueNAS logs stop, check that the syslog Service still has IP `10.1.1.103`
and its ready endpoint matches the VLSingle pod IP. Then check the NAS
[static route](../../../docs/external-dependencies.md#nas) and the Servers to
Servers firewall policy. Verify a fresh message from `atlas` after reconnecting.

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

## Rack UPS

TrueNAS runs NUT as the primary for the USB-connected Eaton 5E 1100i.
Use the `usbhid-ups` driver, port `auto`, identifier `eaton` and start the
UPS service automatically. TrueNAS shuts down on the UPS low-battery signal.
UPS output power-off is disabled. The Talos nodes have no shutdown clients.

Keep Remote Monitor off to avoid wildcard listeners. Add
`LISTEN 10.1.1.15 3493` in the upsd auxiliary parameters alongside the
generated loopback listeners. Hosts that can reach this port can read UPS
status without credentials. Keep the primary password on TrueNAS.

Verify `upsc eaton@localhost` on the NAS. The [exporter](nut-exporter/app/helmrelease.yaml)
reads `eaton@tank.internal` every 15 seconds. In the
[Rack UPS dashboard](https://grafana.rodent.cc/d/rack-ups), runtime is the
UPS estimate in seconds at the current load. Compare it with measured shutdown
time before relying on it for an outage.

The [alerts](nut-exporter/app/prometheusrule.yaml) check battery operation,
low battery, overload, battery replacement and missing status. They use the
existing Pushover route with a one-minute group wait. Notifications depend
on the cluster and internet connection staying up.

## NAS and LAN checks

After replacing the NAS, verify both [exporters](victoria-metrics/app/scrapeconfig.yaml)
in Grafana Explore using `prometheus`.

- smartctl-exporter — `smartctl_device_smart_status{instance="tank.internal:9633"}`
  should return data for each monitored disk.
- node-exporter — `node_zfs_zpool_state{instance="tank.internal:9100",state="online"}`
  should return 1 for each of `boot-pool`, `cauldron` and `tank`.

Update [`ZfsPoolMetricsMissing`](victoria-metrics/app/prometheusrule.yaml) when
changing the pool inventory. Node-exporter reports dataset filesystem sizes, which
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

The [exporter targets](snmp-exporter/app/helmrelease.yaml) are the gateway, two
switches and two access points. Each needs a fixed address, and UniFi must allow
UDP 161 from the Servers zone to the Base network. The Enterprise 8 PoE switch isn't
a target because it doesn't support SNMPv3.

The `snmp-exporter` item in 1Password holds `SNMP_USERNAME` and `SNMP_PASSWORD`.
They must match the SNMPv3 credentials in UniFi Network under CyberSecure →
Traffic Logging. Leave SNMPv1 and v2c off. The exporter uses UniFi's single
password for both SHA authentication and AES privacy.

Check the ExternalSecret and Deployment after changing either.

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
