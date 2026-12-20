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
Prometheus alerts cover receive errors and link changes on physical
interfaces, plus stalled or dropped Talos log delivery.
