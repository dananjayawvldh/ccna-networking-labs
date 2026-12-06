# NET-004 | Multilayer STP & Network Redundancy

**LAB 03 — Exercise B · Intermediate · Cisco Catalyst 3560 and 2960**

## Overview
Configure VLAN 1 spanning tree across two multilayer switches and four dual-connected access switches. Establish MLS0 as the primary root and MLS1 as the preferred backup.

## Network topology
![Original portfolio topology](topology.png)

## Device inventory and proposed interface assignments

| Device | Model | Role |
|---|---|---|
| MLS0 | Catalyst 3560 | Primary root |
| MLS1 | Catalyst 3560 | Secondary root |
| Access1–4 | Catalyst 2960 | Dual-connected access switches |

| Endpoint A | Endpoint B |
|---|---|
| MLS0 Fa0/23–24 | MLS1 Fa0/23–24 (matching ports) |
| MLS0 Fa0/1–4 | Access1–4 Fa0/23, respectively |
| MLS1 Fa0/1–4 | Access1–4 Fa0/24, respectively |

Match the proposed interface numbers to actual cabling. No PCs or Layer 3 routing are specified in this exercise.

## Implementation
1. Enable STP on VLAN 1 on all six switches.
2. Configure primary and secondary root roles on MLS0 and MLS1.
3. Configure the redundant inter-switch connections as trunks.
4. Verify root election and redundant port states.
5. In the isolated Packet Tracer simulation, power off MLS0 or disconnect all its inter-switch links. Allow reconvergence, verify MLS1 becomes root, restore MLS0 and verify recovery.

## Device configurations
- [MLS0 — primary root](configurations/MLS0.txt)
- [MLS1 — secondary root](configurations/MLS1.txt)
- [Access1](configurations/Access1.txt)
- [Access2](configurations/Access2.txt)
- [Access3](configurations/Access3.txt)
- [Access4](configurations/Access4.txt)

## Verification
Run on all six switches:

```text
show spanning-tree vlan 1
show spanning-tree root
show interfaces trunk
show interfaces status
show running-config
```

**Expected:** MLS0 is root and MLS1 is preferred backup when access switches retain default priorities. Redundant ports block as required; exact blocked interfaces depend on bridge IDs and path costs. Classic STP may take tens of seconds to reconverge.

## Troubleshooting and security
Omit the trunk encapsulation command if the interface uses fixed 802.1Q encapsulation. Check cabling, trunk status, VLAN 1 participation and bridge priorities. Keep STP enabled on redundant paths and never enable PortFast on inter-switch links.

## Documentation and validation
[Original configuration PDF](docs/LAB-03-Multilayer-Switch-STP-Configuration.pdf)

Source guide: LAB-3-STP.pdf, page 1, second exercise; configuration adapted from LAB-03-STP-Full-Configuration.pdf. Root commands originate in the exercise; hostnames, ports and trunk settings are proposed implementation choices. Commands have not been executed in Packet Tracer. No actual test evidence or simulator file is supplied.

[Return to collection](../README.md)
