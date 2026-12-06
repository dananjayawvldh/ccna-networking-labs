# NET-015 | Wireless Router & NAT

**LAB 14 · Intermediate · WRT300N · Cisco 2911 · Catalyst 2960**

## Overview
Configure a simulated ISP, a wireless router in Gateway/NAT mode, wired and wireless clients, and LAN DHCP.

## Original topology
![Topology](topology.png)

| Interface / service | Address |
|---|---|
| ISP Gi0/0 | 203.189.72.2/24 |
| WRT WAN | 203.189.72.1/24 |
| WRT WAN gateway | 203.189.72.2 |
| WRT LAN | 192.168.0.1/24 |
| DHCP start | 192.168.0.100 |

## Configuration
- [ISP router IOS](configurations/ISP.txt)
- [Switch3 IOS](configurations/Switch3.txt)
- [WRT300N and clients GUI guide](configurations/WRT300N-and-Clients.md)

Proposed switch ports: Fa0/1–2 for PCs and Fa0/24 for WRT LAN. Confirm cable placement. The Internet port connects only to the simulated ISP.

## Verification
Clients: `ipconfig /all`, `ping 192.168.0.1`, `ping 203.189.72.2`, `tracert 203.189.72.2`. ISP: `show ip interface brief`. Inspect WRT Status for WAN and DHCP clients. Expected: LAN clients receive 192.168.0.x addresses and reach the simulated ISP through NAT.

## Security and limitations
Use the public-looking WAN addresses only in an isolated simulation; they do not establish internet access. Replace default administrator credentials and sample wireless keys. HTTP administration is not secure for production use. The source PDF LAB-14-Wireless-LAN-Router-Configuration.pdf (pages 1–3) contains unmasked credentials and is withheld; the public GUI guide masks these. Not independently executed in Packet Tracer.

[Return to collection](../README.md)
