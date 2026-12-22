# Host and network observability

Before assigning the [syslog Service](victoria-logs/app/service.yaml), reserve
`10.1.1.103` outside the DHCP pool. The load balancer accepts TCP 5140 from
`tank.internal` (`10.1.1.15`). Keep this plaintext feed on the trusted LAN.

## Rollout

1. Allow Flux to reconcile VictoriaLogs and the Talos relay first. Check
   `kubectl -n observability rollout status daemonset/talos-logs-relay`.
   The relay listens on each node's loopback port 6050 and buffers up to
   256 MiB on the host while VictoriaLogs is unavailable.
2. Apply the [Talos configuration](../../../talos/cluster.yaml.j2) one node
   at a time. Check the first node's kernel and service messages before
   proceeding. To retire the relay, remove the Talos destinations first.
3. Set the TrueNAS remote syslog destination to `10.1.1.103:5140` over TCP.
   Confirm a new message arrives with the NAS hostname. The syslog listener
   uses Europe/Oslo for timestamps without a timezone.

## VictoriaLogs migration

Before switching traffic, verify that the VLSingle claim is bound and
`daemonset/vlagent-victoria-metrics` is ready on all five nodes. Forward
port 9428 from `svc/vlsingle-victoria-metrics` in `observability` and run
`_time:5m kubernetes.pod_name:* | stats by (kubernetes.pod_node_name) count()`
in VMUI. Check for fresh logs from each node and compare timestamps and
pod labels with the standalone backend.

After switching, check the syslog Service endpoints against the VLSingle
pod IP and verify fresh messages from each source below. For earlier logs,
select `victoria-logs-history` in Grafana. The standalone backend keeps
its original PVC and expires data after 90 days. Retire it and the history
datasource once the last pre-cutover logs expire. Keep the syslog Service
when removing the old HelmRelease.

To roll back, revert the traffic switch and verify the standalone collector
and TCP listener are ready again. Keep VLSingle available for logs written
during the cutover.

## Verification

In [Grafana Explore](https://grafana.rodent.cc/explore), select `victoria-logs`.
The existing anonymous Grafana viewer can query this source. Use these
LogsQL filters to check the three inputs.

| Source         | Query                            |
| -------------- | -------------------------------- |
| Talos services | `node:="node-1" talos-service:*` |
| Kernel         | `node:="node-1" facility:*`      |
| TrueNAS        | `hostname:="atlas"`              |

Check the DRM dashboard on the three GPU nodes during a Silo transcode.
Use [Hubble](https://hubble.rodent.cc) for recent flows and the Hubble
Grafana dashboards for historical flow, drop, TCP and ICMP metrics.
VMAlert rules cover receive errors and link changes on physical
interfaces, plus stalled or dropped Talos log delivery.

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

After rotating credentials, wait for the ExternalSecret to sync and run
`kubectl -n observability rollout restart deployment/snmp-exporter` to
reload the mounted credentials.
