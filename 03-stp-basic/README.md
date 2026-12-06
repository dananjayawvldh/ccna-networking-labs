# NET-003 | Spanning Tree Protocol (STP)

**LAB 03 — Exercise A · Beginner · Cisco Catalyst 2950-24 · Layer 2 redundancy**

## Overview
Build a redundant three-switch network with three PCs. Keep STP active on VLAN 1 and observe root bridge election, loop prevention and recovery after a link failure.

## Network topology
![Original portfolio topology](topology.png)

## Addressing and interface assignments

| PC location | IPv4 address | Subnet mask |
|---|---|---|
| Switch0 | 192.168.1.3 | 255.255.255.0 |
| Switch1 | 192.168.1.1 | 255.255.255.0 |
| Switch2 | 192.168.1.2 | 255.255.255.0 |

No default gateway is required for this same-subnet exercise.

| Endpoint A | Endpoint B |
|---|---|
| Switch0 Fa0/24 | Switch1 Fa0/24 |
| Switch0 Fa0/23 | Switch2 Fa0/24 |
| Switch1 Fa0/23 | Switch2 Fa0/23 |
| Each PC | Local switch Fa0/1 |

These interface assignments are proposed in the guide; match actual simulator cabling.

## Implementation
1. Configure the PC addresses and connect the triangular topology.
2. Enable STP for VLAN 1 and retain default bridge priorities for initial election.
3. Configure access and trunk ports, enabling PortFast on PC-facing ports only.
4. Observe root election and forwarding/blocked port states.
5. Test connectivity before and after disconnecting a forwarding inter-switch link; restore the link afterward.

## Device configurations
- [Switch0](configurations/Switch0.txt)
- [Switch1](configurations/Switch1.txt)
- [Switch2](configurations/Switch2.txt)

## Verification
```text
show spanning-tree
show spanning-tree vlan 1
show interfaces trunk
show interfaces status
```

From the PC on Switch1: ping 192.168.1.3 and run a continuous ping to 192.168.1.2 during the failover test.

**Expected:** lowest bridge ID wins; a redundant port blocks as required. The exact blocked port depends on bridge IDs and path costs. Temporary ping loss may occur during reconvergence.

## Security and operational notes
Never disable STP on a live redundant topology. The guide contains an optional isolated simulation exercise for disabling and restoring STP only after removing the physical loop. The published device configuration files deliberately omit that optional unsafe-in-production demonstration. Keep PortFast restricted to confirmed end-device ports.

## Documentation and validation
[Original configuration PDF](docs/LAB-03-STP-Basic-Configuration.pdf)

Configuration reviewed against the guide; simulator test results have not been independently established.

[Return to collection](../README.md)
