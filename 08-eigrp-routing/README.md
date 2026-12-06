# NET-008 | EIGRP Dynamic Routing

**LAB 07 · Intermediate · Cisco 2911 · Catalyst 2960 · EIGRP AS 1**

## Overview
Connect two routers over a serial link. Each router serves two VLANs through 802.1Q subinterfaces. Exchange selected LAN routes using EIGRP autonomous system 1.

## Network topology
![Original topology](topology.png)

| VLAN | Router | PC address | Gateway |
|---|---|---|---|
| 10 | R1 | 192.168.10.1 | 192.168.10.254 |
| 20 | R1 | 192.168.20.1 | 192.168.20.254 |
| 30 | R2 | 192.168.30.1 | 192.168.30.254 |
| 40 | R2 | 192.168.40.1 | 192.168.40.254 |

All addresses use /24 masks. Serial0/0/0 on R1 and R2 uses 10.10.10.1 and 10.10.10.2 respectively. Each local switch G0/1 trunks to its router G0/0.

## Implementation and configurations
- [R1](configurations/R1.txt)
- [R2](configurations/R2.txt)
- [Switch0](configurations/Switch0.txt)
- [Switch1](configurations/Switch1.txt)

Configure VLANs, trunks, router subinterfaces and serial connectivity. Verify the DCE end with `show controllers serial 0/0/0`; apply `clock rate 64000` only on the confirmed DCE router. The source diagram indicates R1, but the device files leave clocking conditional.

**Intentional routing omission:** R2 does not advertise 192.168.40.0/24, as specified in the source. VLAN 40 remains directly connected on R2. This is a routing demonstration, not an access-control policy.

## Verification
```text
show ip interface brief
show ip eigrp neighbors
show ip eigrp topology
show ip route eigrp
show ip protocols
```

Expected: one adjacency per router. R1 learns 192.168.30.0/24 via 10.10.10.2; R2 learns 192.168.10.0/24 and 192.168.20.0/24 via 10.10.10.1. R1 does not learn VLAN 40. Test two-way pings between VLANs 10/20 and 30; a VLAN 10 to VLAN 40 ping should fail in this design, while VLAN 30 to VLAN 40 should succeed locally through R2.

## Security and troubleshooting
Verify AS number, serial interface state, network statements, VLAN membership, trunk lists and gateways. Do not mistake absent route advertisements for security isolation; enforce actual access-control policy where required.

## Documentation and validation
[Original configuration PDF](docs/LAB-07-Dynamic-Routing-EIGRP-Configuration.pdf). Device commands follow the guide; conditional clocking is documented separately. Expected outcomes only; not independently executed in Packet Tracer.

[Return to collection](../README.md)
