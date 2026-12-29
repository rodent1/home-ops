# Network and NAS dependencies

The cluster relies on these UniFi and TrueNAS settings. They aren't managed from
this repository, so check them when adding a node, moving a service or replacing
hardware.

## Servers network

Nodes, the NAS and LoadBalancer Services share `10.1.1.0/24`.

| Addresses                    | Use                           |
| ---------------------------- | ----------------------------- |
| `10.1.1.1`                   | UniFi gateway and BGP peer    |
| `10.1.1.15`                  | TrueNAS, `tank.internal`      |
| `10.1.1.30`                  | Kubernetes API LoadBalancer   |
| `10.1.1.31` to `10.1.1.35`   | Nodes, from DHCP reservations |
| `10.1.1.50` to `10.1.1.99`   | UniFi dynamic DHCP range      |
| `10.1.1.100` to `10.1.1.254` | LoadBalancer Services         |

Maintain two DNS records manually in UniFi. Point `unifi.internal` at the gateway
(`10.1.1.1`) and `k8s.internal` at the API LoadBalancer (`10.1.1.30`).

Keep the DHCP range clear of the
[Cilium pool](../kubernetes/apps/kube-system/cilium/app/networking.yaml).
LoadBalancer addresses are only announced to the gateway over
[BGP](../kubernetes/apps/kube-system/cilium/README.md). Nothing answers ARP for
them, so a host on the Servers network needs a route through `10.1.1.1` to reach
one.

[Talos](../talos/cluster.yaml.j2) sets an MTU of 9000 on every node. The NAS uses
9000 too, and the UniFi switches and gateway need jumbo frames enabled.

## Firewall

The Servers network has its own UniFi firewall zone. A custom zone blocks traffic
to other internal zones and routed traffic within itself unless a policy allows
it. The cluster needs these policies.

| From             | To                                 | Needed for                                 |
| ---------------- | ---------------------------------- | ------------------------------------------ |
| Trusted and Base | Servers                            | Apps, `kubectl`, NFS and UniFi device logs |
| Servers          | Servers                            | NAS syslog, which goes through the gateway |
| Servers          | UniFi devices, UDP 161             | SNMP monitoring                            |
| Servers          | Hue Bridge, port 443               | Home Assistant                             |
| Servers          | Roborock vacuum, port 58867        | Home Assistant                             |
| Servers          | Adax heater, port 80               | Home Assistant                             |
| NVIDIA Shield    | `envoy-external` `10.1.1.101`, 443 | Silo and other apps                        |

The Shield policy matches the IoT client by MAC address. The three Home Assistant
policies match by IP, so each device needs a fixed address in UniFi.
When Home Assistant gains another local integration on the IoT network,
reserve the device's address and add a policy for it. A missing policy shows up as
a timeout from the pod while the same request works from a trusted computer.

qBittorrent is the only port forward. It sends TCP 50413 to `10.1.1.203`.

## NAS

TrueNAS provides NFS for media, S3 for [backups](../bootstrap/README.md) and the
metrics and logs described in the [observability guide](../kubernetes/apps/observability/README.md).

- **NFS:** the `/mnt/tank/Media` export only accepts listed hosts. Add a new
  node's address before scheduling media apps on it. Clients are mapped to
  `homeops`, UID and GID 1000.
- **S3:** the `kopiur` and `postgres` buckets are served over HTTP on port 9000.
  Both use the access key in the `truenas-s3` 1Password item, so rotating it
  affects database and app volume backups together.
- **Static route:** `10.1.1.103/32` through `10.1.1.1` lets the NAS reach the
  [syslog Service](../kubernetes/apps/observability/victoria-metrics/app/service.yaml).
  Update the route if that address changes.
- **MTU:** both `bond0` and the `br0` bridge that holds the NAS address are set to 9000.
  After replacing a network card, set the new interface and `br0`.
