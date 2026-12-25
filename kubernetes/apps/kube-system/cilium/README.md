# Cilium BGP with UniFi

Cilium announces LoadBalancer addresses to the UniFi gateway over BGP. The gateway
uses AS 64513 and the nodes use AS 64514.

## Gateway configuration

Upload this FRR configuration as the BGP configuration in UniFi Network. Add a
`neighbor` line for each new node.

```conf
# FRRouting Configuration
#
router bgp 64513
  bgp router-id 10.1.1.1
  no bgp ebgp-requires-policy

  redistribute connected
  redistribute static

  neighbor k8s peer-group
  neighbor k8s remote-as 64514

  neighbor 10.1.1.31 peer-group k8s
  neighbor 10.1.1.32 peer-group k8s
  neighbor 10.1.1.33 peer-group k8s
  neighbor 10.1.1.34 peer-group k8s
  neighbor 10.1.1.35 peer-group k8s

  address-family ipv4 unicast
    neighbor k8s activate
    neighbor k8s send-community all
    neighbor k8s soft-reconfiguration inbound
```

## Cilium configuration

[networking.yaml](app/networking.yaml) holds the other side of the peering.

| Resource                   | Purpose                                         |
| -------------------------- | ----------------------------------------------- |
| `CiliumLoadBalancerIPPool` | Addresses available to LoadBalancer Services    |
| `CiliumBGPClusterConfig`   | Peers every node with the gateway at `10.1.1.1` |
| `CiliumBGPPeerConfig`      | Session timers and address family               |
| `CiliumBGPAdvertisement`   | Announces the LoadBalancer IP of every Service  |

The pool must stay clear of hosts and the UniFi DHCP range. See the
[address plan](../../../../docs/external-dependencies.md#servers-network) before
changing it.

## Verification

Every node should show an established session. The gateway should list a BGP route
for each LoadBalancer address.

```sh
kubectl get ciliumbgpnodeconfigs -o yaml | grep peeringState
kubectl get services -A --field-selector spec.type=LoadBalancer
```
