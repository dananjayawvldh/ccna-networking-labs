# NET-014 | Wireless LAN Access Point

**LAB 13 · Beginner · Cisco 2911 / AccessPoint-PT**

## Overview
Bridge three wireless clients (laptop, PC, smartphone) to a router-provided DHCP network using WPA2-PSK and AES.

## Original topology
![Topology](topology.png)

| Setting | Value |
|---|---|
| Network | 192.168.10.0/24 |
| Gateway | 192.168.10.254 |
| DHCP leases | 192.168.10.16–253 |
| DNS | 192.168.10.8 |
| SSID | nibm_it |
| Channel | 6 |

## Configuration
- [Router0 IOS commands](configurations/Router0.txt)
- [AP and client graphical settings](configurations/AccessPoint-and-Clients.md)

The router supplies DHCP; the AP bridges traffic. The guide identifies Port 1 as the radio settings interface; confirm wired port labels in your simulator because the topology labels differ.

## Verification
Router: `show ip dhcp binding`, `show ip dhcp pool`, `show ip interface brief`. Clients: check assigned addresses, ping 192.168.10.254 and another client's actual address. Three leases are expected. The original topology includes one client address snapshot, not independent end-to-end test evidence.

## Security and limitations
Use a disposable strong PSK in the isolated lab. The specified DNS server is not shown in the topology; name resolution is not tested. Original source PDF (LAB-13-Wireless-LAN-AP-Configuration.pdf, pages 1–2) is withheld because it contains an unmasked PSK. The public extracts preserve settings with the key masked. Not independently executed in Packet Tracer.

[Return to collection](../README.md)
