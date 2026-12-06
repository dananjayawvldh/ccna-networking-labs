# NET-009 | HSRP & Gateway Redundancy

**LAB 08 · Intermediate · Cisco Packet Tracer · HSRP / EIGRP**

## Overview
Four Cisco 2911 routers, two 2960 switches and two PCs demonstrate resilient default gateways using HSRP group 1, preemption and WAN interface tracking.

## Network topology
![Original topology](topology.png)

## Addressing plan

All masks are /24.

| Device | Interface | Address |
|---|---|---|
| R1 | G0/0 | 192.168.1.1 |
| R2 | G0/0 | 192.168.1.2 |
| HSRP | Virtual gateway | 192.168.1.3 |
| R1 | S0/0/0 | 10.10.1.2 |
| R3 | S0/0/0 | 10.10.1.1 |
| R2 | S0/0/0 | 10.10.2.2 |
| R3 | S0/0/1 | 10.10.2.1 |
| R3 | G0/0 | 10.10.3.1 |
| R4 | G0/0 | 10.10.3.2 |
| PC0 | NIC | 192.168.1.10 |
| PC1 | NIC | 192.168.1.11 |

Both PCs use gateway 192.168.1.3.

## Implementation and device files
- [R1.txt](configurations/R1.txt)
- [R2.txt](configurations/R2.txt)
- [R3.txt](configurations/R3.txt)
- [R4.txt](configurations/R4.txt)
- [Switch0.txt](configurations/Switch0.txt)
- [Switch1.txt](configurations/Switch1.txt)

Install compatible serial modules with power off. Switch ports Gi0/1 (router), Gi0/2 (other switch) and Fa0/1 (PC) are proposed assignments, all VLAN 1. Verify DCE cable orientation with `show controllers serial 0/0/0`; configure `clock rate 64000` only on confirmed DCE interfaces. R1 and R2 are marked DCE in the source diagram.

## Verification
```text
show standby brief
show standby
show ip eigrp neighbors
show ip route
show ip interface brief
```
From PC0 ping 10.10.3.1 and 10.10.3.2 and trace 10.10.3.1. R1 priority 109 should win over R2 priority 100. In the isolated simulator, shut R1 serial link: tracking should reduce its priority to 99 and R2 should become active. Restore the link and check preemption. If tracking is unsupported, test LAN-interface failure instead.

## Security and limitations
HSRP provides availability, not access control. Test disruptive changes only in the isolated simulator. R4 uses a return default route.

[Original configuration PDF](docs/LAB-08-HSRP-Configuration.pdf). Commands follow the guide; DCE clocking remains conditional. Expected results only; no independent Packet Tracer execution.

[Return to collection](../README.md)
