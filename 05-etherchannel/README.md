# NET-005 | EtherChannel & Link Aggregation

**LAB 04 · Intermediate · Cisco Catalyst 2960-24TT**

## Overview
Bundle two Gigabit Ethernet trunks into Port-channel1 using PAgP desirable mode. Explore destination-MAC load balancing and link redundancy.

## Network topology
![Original topology](topology.png)

| Endpoint | Address / connection |
|---|---|
| PC on Switch0 | 192.168.10.1/24 |
| PC on Switch1 | 192.168.10.2/24 |
| PC access ports | Fa0/1 (proposed), VLAN 1 |
| Inter-switch links | Gi0/1 to Gi0/1; Gi0/2 to Gi0/2 |

No default gateway is required.

## Implementation
Configure matching trunks and PAgP channel group 1 on both switches. Set destination-MAC load balancing and confirm both members join the logical port-channel. A single flow is not expected to use both physical links simultaneously.

## Device configurations
- [Switch0](configurations/Switch0.txt)
- [Switch1](configurations/Switch1.txt)

## Verification
```text
show etherchannel summary
show etherchannel load-balance
show interfaces trunk
show spanning-tree vlan 1
show interfaces port-channel 1
```
Expected: Po1(SU), PAgP, Gi0/1(P) and Gi0/2(P). Start a continuous ping to 192.168.10.2; in the isolated simulator shut down Gi0/1, verify connectivity via Gi0/2, then restore Gi0/1.

## Security and troubleshooting
Keep STP enabled. Match channel-group, PAgP mode, trunk settings, speed and duplex. Apply PortFast only to confirmed PC-facing interfaces.

## Documentation and validation
[Original configuration PDF](docs/LAB-04-EtherChannel-Configuration.pdf). Commands transcribed from the guide; expected results only, not executed in Packet Tracer.

[Return to collection](../README.md)
