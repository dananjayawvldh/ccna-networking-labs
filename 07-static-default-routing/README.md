# NET-007 | Static & Default Routing

**LAB 06 · Beginner · Cisco 2911 and Catalyst 2960**

## Overview
Connect three LANs over two serial links and compare next-hop static routes, exit-interface routes and a default route.

## Network topology
![Original topology](topology.png)

| Device | Interface | IPv4 /24 |
|---|---|---|
| R1 | G0/0 | 192.168.1.254 |
| R1 | S0/0/0 | 10.10.10.1 |
| R2 | G0/0 | 192.168.2.254 |
| R2 | S0/0/0 | 10.10.10.2 |
| R2 | S0/0/1 | 10.10.11.2 |
| R3 | G0/0 | 192.168.3.254 |
| R3 | S0/0/0 | 10.10.11.1 |

PCs 1–3 use 192.168.1.1, 192.168.2.1 and 192.168.3.1 respectively, with their local router's .254 address as gateway. All masks are /24.

## Device configurations
- [R1](configurations/R1.txt) · [Switch0](configurations/Switch0.txt)
- [R2](configurations/R2.txt) · [Switch1](configurations/Switch1.txt)
- [R3](configurations/R3.txt) · [Switch2](configurations/Switch2.txt)

R1 uses next-hop routes; R2 uses exit-interface routes over serial links; R3 uses a default route. Identify the DCE end with `show controllers serial 0/0/0` (or 0/0/1). Apply `clock rate 64000` only on the confirmed DCE interface; this conditional step is not embedded in the device files.

## Verification
Run `show ip interface brief`, `show ip route`, and `show running-config` on routers. Verify switch port status and VLAN membership. Ping local gateways and remote PCs; trace the route from PC3 to PC1.

Expected: R1 has three S routes, R2 two S routes and R3 an S* default route. All three PCs should communicate.

## Security and troubleshooting
Verify serial encapsulation, cabling, DCE clocking, return routes and PC gateways. Use only isolated lab networks; avoid deploying a default route without confirming the intended upstream path.

## Documentation and validation
[Original configuration PDF](docs/LAB-06-Static-and-Default-Routing-Configuration.pdf). The PC access port and clock rate are proposed in the guide. Commands have not been executed in Packet Tracer.

[Return to collection](../README.md)
