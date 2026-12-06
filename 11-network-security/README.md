# NET-011 | Network Security & Device Hardening

**LAB 10 · Advanced (collection classification) · Cisco IOS · Packet Tracer**

## Overview
Demonstrate local authentication, SSHv2, login protection, centralized Syslog, NTP, configuration backup and switch port security in an isolated lab.

## Network topology
![Original topology](topology.png)

| Device | IPv4 /24 | Gateway |
|---|---|---|
| Router core_1 G0/0 | 192.168.10.1 | — |
| Test PC | 192.168.10.10 | 192.168.10.1 |
| Server-PT | 192.168.10.100 | 192.168.10.1 |

Switch ports Gi0/1 (router), Fa0/1 (PC), Fa0/2 (server) are proposed in the guide.

## Device configurations
- [core_1 — hardened SSH baseline](configurations/core_1.txt)
- [AccessSW — dynamic port security](configurations/AccessSW.txt)
- [Server-PT — graphical settings](configurations/Server-PT.md)

**Replace all angle-bracket secret placeholders before applying commands.** The original PDF explicitly labels its example passwords simulation-only; do not use them in any live system. The reusable router file deliberately skips the initial Telnet demonstration and uses SSH. If the platform supports only VTY 0–4, configure the supported lines instead. Keep console access available during login-protection tests. RSA generation is interactive.

## Verification
Router: `show ip ssh`, `show login`, `show logging`, `show ntp status`, `show ntp associations`, `show clock`.

Switch: `show port-security interface FastEthernet0/1`, `show port-security address`, `show mac address-table`.

From the test PC use SSH with a configured lab account. In the isolated simulator test three failed logins within 60 seconds and observe the expected 120-second quiet period. Check server logs. Use `copy running-config tftp:` only in the isolated exercise with disposable configuration data and confirm the file in Server-PT.

## Security notes
Telnet and TFTP transmit without encryption. Prefer SSH and protected backup transport in production. Password-encryption does not replace strong secrets. Debug-level logging can be noisy; tune logging for operational needs. Dynamic port security permits four MAC addresses and restricts violations on the PC port; the source's static one-MAC alternative is separate and must use the actual authorized PC MAC. Do not apply the PC policy to the uplink.

## Documentation and validation
[Original configuration PDF — contains explicitly designated simulation-only example passwords](docs/LAB-10-Network-Security-Configuration.pdf). No actual production credentials were identified in the reviewed text. The original is retained for educational fidelity; standalone configuration secrets are masked. Commands and feature availability have not been tested in Packet Tracer.

[Return to collection](../README.md)
