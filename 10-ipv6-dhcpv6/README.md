# NET-010 | IPv6 VLANs & Stateful DHCPv6

**LAB 09 · Intermediate · Cisco 2911 · Catalyst 2960**

## Overview
Configure two VLANs and stateful DHCPv6 using router subinterfaces. Router advertisements supply default gateways, while DHCPv6 supplies global addresses and DNS information.

## Network topology
![Original topology](topology.png)

| VLAN | Prefix | Link-local gateway | Ports |
|---|---|---|---|
| 10 IT | 2001:db8:cab:1::/64 | FE80::1 | Fa0/1–2 |
| 20 USER | 2001:db8:cab:2::/64 | FE80::2 | Fa0/3–4 |

DNS: 2001:db8:cab::8888 (lab placeholder, not operational).

## Device configurations
- [Router1](configurations/Router1.txt)
- [Switch1](configurations/Switch1.txt)

Enable IPv6 routing, configure DHCPv6 pools and managed flags, trunk VLANs 10 and 20, then select Desktop > IP Configuration > IPv6 Automatic on all four PCs.

## Verification
```text
show ipv6 interface brief
show ipv6 interface GigabitEthernet0/0.10
show ipv6 dhcp pool
show ipv6 dhcp binding
show ipv6 route
```
From PC1 ping the actual global IPv6 address of PC4. Check assigned address, link-local gateway and DNS. If no address is assigned, check VLAN membership, trunks, router advertisements and simulator DHCPv6 support.

## Security and limitations
The documentation prefix is intended for isolated labs. If the no-autoconfig command is unavailable, omit it; SLAAC may coexist with DHCPv6. No actual simulator results are claimed.

[Original configuration PDF](docs/LAB-09-IPv6-VLANs-and-DHCP-Configuration.pdf)

[Return to collection](../README.md)
