# NET-013 | Management VLAN & Remote Administration

**LAB 12 · Intermediate · Cisco 2911 / 2960**

## Overview
Separate user VLAN 10 from management VLAN 50 using router-on-a-stick and DHCP. The original exercise intentionally permits Telnet from the user VLAN; this is not a production security design.

## Original topology
![Topology](topology.png)

| Device | Address /24 |
|---|---|
| R1 VLAN 10 | 192.168.10.254 |
| R1 VLAN 50 | 192.168.50.1 |
| S1 / S2 / S3 management | 192.168.50.2 / .3 / .4 |
| Two PCs | DHCP 192.168.10.11–253 |

## Implementation and configurations
- [R1.txt](configurations/R1.txt)
- [S1.txt](configurations/S1.txt)
- [S2.txt](configurations/S2.txt)
- [S3.txt](configurations/S3.txt)

S1 Gi0/1 connects to R1, Gi0/2 to S2 Gi0/1, Fa0/24 to S3 Gi0/1. Downstream PC ports Fa0/1. These assignments are proposed in the source. Select DHCP on both PCs. Replace placeholders with disposable secrets before use; use available VTY lines if 0–15 is unsupported.

## Verification
Switches: `show vlan brief`, `show interfaces trunk`, `show ip interface brief`. R1: `show ip dhcp binding`. PCs: `ipconfig /all`, ping 192.168.50.1 through .4, then in the isolated simulator test `telnet 192.168.50.2` (repeat for .3 and .4).

## Security
Telnet sends credentials without encryption. Use SSH, unique accounts and restricted management access in production. Public DNS requires connectivity.

## Source and validation
LAB-12-Management-VLAN-Telnet-Configuration.pdf, pages 1–5. Original PDF withheld from public release because it contains plaintext credentials. The configuration extracts above mask those values. No simulator execution is verified.

[Return to collection](../README.md)
