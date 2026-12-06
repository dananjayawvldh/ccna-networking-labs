# NET-006 | Router-Based & Dedicated DHCP Server

**LAB 05 · Beginner · Cisco Packet Tracer**

## Overview
Extend LAB 01 with Router0 DHCP for VLANs 10 and 20 and Server-PT DHCP for VLAN 30.

## Network topology
![Original topology](topology.png)

| VLAN | Subnet | Gateway | DHCP source | Expected lease range |
|---|---|---|---|---|
| 10 | 192.168.1.0/24 | 192.168.1.254 | Router0 | .11–.253 |
| 20 | 192.168.2.0/24 | 192.168.2.254 | Router0 | .11–.253 |
| 30 | 192.168.3.0/24 | 192.168.3.254 | Server-PT | .30–.253 |

## Implementation and configurations
- [Router0](configurations/Router0.txt)
- [Switch0](configurations/Switch0.txt)
- [Switch1](configurations/Switch1.txt)
- [Server-PT graphical settings](configurations/Server-PT.md)

Configure the three VLANs, trunks and router subinterfaces. Switch0 Fa0/7 is the proposed server port. If migrating from LAB 01, remove obsolete DHCP pools, including ACCOUNTS, before enabling the dedicated server. The original lab's helper address is not needed because the server and VLAN 30 clients share a broadcast domain; it is omitted from the executable configuration as directed by the guide. Select DHCP on each PC.

## Verification
Router: `show ip dhcp binding`, `show ip dhcp pool`, `show ip interface brief`. Switches: `show vlan brief`, `show interfaces trunk`. Clients: `ipconfig /all`, ping the local gateway, server 192.168.3.1 and actual remote client addresses.

## Security and troubleshooting
Avoid overlapping pools and rogue DHCP services. Check VLAN membership, trunk lists, router interfaces and server service status. DNS 192.168.1.8 is preserved from the source and requires a configured DNS service for name resolution. Router bindings show only router-issued leases.

## Documentation and validation
[Original configuration PDF](docs/LAB-05-DHCP-Configuration.pdf). Proposed port assignments and corrected server pool limit are retained from the guide. Expected results only; simulator execution is not independently verified.

[Return to collection](../README.md)
