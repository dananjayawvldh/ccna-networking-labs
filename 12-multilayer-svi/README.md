# NET-012 | Multilayer SVI & Inter-VLAN Routing

**LAB 11 · Intermediate · Catalyst 3650 · Cisco 2911 · Catalyst 2960**

## Overview
Implement Layer 3 switching using switch virtual interfaces on a Catalyst 3650, two access switches, six PCs and a fiber-connected server. A transit VLAN connects the multilayer switch to Router0.

## Network topology
![Original topology](topology.png)

## Addressing plan

| VLAN | Purpose | SVI /24 |
|---|---|---|
| 100 | R&D | 192.168.100.254 |
| 101 | IT | 192.168.101.254 |
| 102 | Sales | 192.168.102.254 |
| 10 | Transit | 10.10.10.1 |

Router0 G0/0: 10.10.10.2/24.

| End device | IP address /24 | Gateway |
|---|---|---|
| Switch0 PC1 | 192.168.100.1 | 192.168.100.254 |
| Switch0 PC2 | 192.168.101.1 | 192.168.101.254 |
| Switch0 PC3 | 192.168.102.1 | 192.168.102.254 |
| Switch1 PC1 | 192.168.100.5 | 192.168.100.254 |
| Switch1 PC2 | 192.168.101.5 | 192.168.101.254 |
| Switch1 PC3 | 192.168.102.5 | 192.168.102.254 |
| Server | 192.168.101.100 | 192.168.101.254 |

## Implementation and device files
- [MLS1.txt](configurations/MLS1.txt)
- [Router0.txt](configurations/Router0.txt)
- [Switch0.txt](configurations/Switch0.txt)
- [Switch1.txt](configurations/Switch1.txt)

Connect server fiber to MLS1 Gi1/1/1, Router0 to Gi1/0/22, Switch0 to Gi1/0/24 and Switch1 to Gi1/0/23. Access switches use Fa0/1–3 for VLANs 100–102 and Gi0/1 as uplink. Confirm actual interface numbering. Install PT-HOST-NM-1FGE and GLC-LH-SMD modules if supported; power down before hardware changes. Enable IP routing on MLS1; Router0 uses three static return routes.

## Verification
```text
show vlan brief
show interfaces trunk
show ip interface brief
show ip route
```
Confirm all four SVIs are up/up (each needs an active forwarding port in its VLAN). From 192.168.100.1 ping 192.168.101.5, 192.168.102.5, 10.10.10.2 and 192.168.101.100; trace 192.168.101.5. Inter-VLAN routing occurs on the 3650, not router subinterfaces.

## Security and limitations
Restrict trunks to required VLANs as in the source. VLAN separation alone is not an access-control policy; use appropriate Layer 3 controls if isolation is required. Hardware and commands have not been tested in Packet Tracer.

[Original configuration PDF](docs/LAB-11-Interface-VLAN-Configuration.pdf)

[Return to collection](../README.md)
