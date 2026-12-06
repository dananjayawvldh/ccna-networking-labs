# NET-002 | VLAN Trunking Protocol (VTP)

**LAB 02 · Beginner · Cisco Catalyst 2950-24 · Layer 2**

## Overview
Configure VTP version 2 in a common domain to distribute VLAN information from a server to client switches over trunks. The transparent switch forwards VTP advertisements without synchronizing its local VLAN database.

## Network topology
![Original portfolio topology](topology.webp)

## Device roles

| Device | VTP mode | Trunk ports |
|---|---|---|
| Switch0 | Server | Fa0/24 |
| Switch1 | Client | Fa0/23, Fa0/24 |
| Switch2 | Transparent | Fa0/23, Fa0/24 |
| Switch3 | Client | Fa0/24 |

The configuration guide uses domain `nibm`, VTP version 2 and example VLANs 10 (IT), 20 (Sales), 30 (Accounts). VLAN selection was open in the original exercise.

## Implementation
1. Check VTP status on fresh lab switches.
2. Configure domain, version, mode and trunk ports on each switch.
3. Create the example VLANs on Switch0.
4. Verify synchronization and compare the transparent switch's local database.

## Device configurations
- [Switch0 — server](configurations/Switch0.txt)
- [Switch1 — client](configurations/Switch1.txt)
- [Switch2 — transparent](configurations/Switch2.txt)
- [Switch3 — client](configurations/Switch3.txt)

Switch0's file includes the VLAN creation procedure after its initial setup.

## Verification
```text
show vtp status
show vlan brief
show interfaces trunk
```

**Expected:** server and clients list the example VLANs; Switch2 does not automatically learn them. Create VLANs locally on Switch2 only if user traffic requires them.

## Security and troubleshooting
Check the configuration revision and VTP domain before connecting reused switches to avoid unintended VLAN database changes. Check trunk status, domain, version and device modes if propagation fails. If authentication is configured, check that the participating switches use matching credentials.

## Documentation and validation
[Original configuration PDF](docs/LAB-02-VTP-Configuration.pdf)

Commands were reviewed against the supplied guide. No actual simulator execution is established by this documentation.

[Return to collection](../README.md)
