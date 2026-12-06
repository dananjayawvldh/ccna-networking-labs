# NET-001 | VLAN Segmentation, Inter-VLAN Routing & DHCP

**LAB 01 · Beginner · Cisco Packet Tracer · Routing and switching**

## Overview
Segment nine PCs into three departments across two Catalyst 2960 switches. A Cisco 2911 router supplies inter-VLAN connectivity using 802.1Q subinterfaces and three DHCP pools.

## Network topology
![Original portfolio topology](topology.webp)

The image is the original portfolio asset. Use the interface assignments in the configuration guide and confirm actual cabling in the simulator.

## IPv4 addressing

| VLAN | Department | Subnet | Default gateway |
|---|---|---|---|
| 10 | IT | 192.168.1.0/24 | 192.168.1.254 |
| 20 | Sales | 192.168.2.0/24 | 192.168.2.254 |
| 30 | Accounts | 192.168.3.0/24 | 192.168.3.254 |

## Implementation
1. Configure VLANs and access ports on both switches.
2. Configure the switch-to-router and inter-switch trunks for VLANs 10, 20 and 30.
3. Configure router subinterfaces and DHCP pools; exclude the three gateway addresses.
4. Set all nine PCs to DHCP.

## Device configurations
- [HO_router_1](configurations/HO_router_1.txt)
- [Switch_1](configurations/Switch_1.txt)
- [Switch_2](configurations/Switch_2.txt)

Commands are transcribed from the configuration PDF. Optional hardening is documented separately in the PDF. The DNS address 8.8.8.8 is optional and requires connectivity.

## Verification
Router: `show ip interface brief`, `show ip dhcp binding`, `show ip dhcp pool`, `show ip dhcp conflict`, `show ip route`.

Switches: `show vlan brief`, `show interfaces trunk`, `show interfaces status`, `show mac address-table`.

Clients: `ipconfig /all`; ping the assigned gateway and actual addresses of same-VLAN and other-VLAN clients.

**Expected results:** all nine clients receive addresses in their respective subnets and can reach other VLANs via the router.

## Security and troubleshooting
Apply PortFast and BPDU Guard only to confirmed PC-facing ports. Shut down confirmed unused ports. Never apply these edge-port settings to inter-switch trunks. Check access VLANs, trunk VLAN lists, gateway interfaces and DHCP pools if leases fail.

## Documentation and validation
[Original configuration PDF](docs/LAB-01-VLAN-DHCP-No-Topology.pdf)

The source guide explicitly states that commands have not been executed in Packet Tracer. Results above are expected, not independently verified. No simulator project file or test capture is included.

[Return to collection](../README.md)
