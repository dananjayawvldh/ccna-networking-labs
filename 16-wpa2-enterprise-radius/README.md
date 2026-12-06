# NET-016 | WPA2-Enterprise & RADIUS Authentication

**LAB 15 · Advanced · WRT300N · Server-PT AAA · Catalyst 2960**

## Overview
Configure centralized wireless authentication using WPA2 Enterprise, AES and a RADIUS server. Use separate test accounts for wireless clients instead of a shared Wi-Fi password.

## Original topology
![Topology](topology.png)

| Device / service | Value |
|---|---|
| WRT LAN | 192.168.0.1/24 |
| RADIUS server | 192.168.0.254/24 |
| Server gateway | 192.168.0.1 |
| DHCP start | 192.168.0.100 |
| RADIUS UDP port | 1645 |
| SSID | nibm |

## Configuration
- [Switch0 IOS](configurations/Switch0.txt)
- [WRT300N graphical settings](configurations/WRT300N.md)
- [Server-PT AAA configuration](configurations/Server-PT-AAA.md)
- [Wireless and wired client settings](configurations/Clients.md)

Switch Fa0/1 connects to Server-PT, Fa0/2 to PC0 and Fa0/24 to WRT LAN. Configure the server and WRT on the same LAN. Match the RADIUS secret, client IP and port at both ends. Replace all credential placeholders with disposable lab-only values.

## Verification
Confirm PC0 can reach the RADIUS server. Authenticate each wireless client and check its DHCP address. From laptop: `ipconfig /all`, `ping 192.168.0.1`, `ping 192.168.0.254`. In the isolated simulator test a wrong password and restore the correct one. Expected: unsuccessful authentication with the wrong password and successful association and DHCP with valid credentials.

## Security and limitations
The source uses legacy UDP 1645 and simplified Packet Tracer authentication. Modern deployments commonly use UDP 1812 and certificate-based EAP with server validation. Avoid shared or reused user passwords. Confirm AAA availability and DHCP pool exclusions.

The original LAB-15-WPA2-Enterprise-RADIUS-Configuration.pdf (pages 1–3) contains unmasked shared secrets and account passwords; it is withheld from public release. Public configuration extracts preserve the technical settings while masking secrets. No independent simulator execution is verified.

[Return to collection](../README.md)
