# Wireless router graphical configuration

Connect the switch to a WRT LAN port, not Internet.

## Setup > Basic Setup
| Setting | Value |
|---|---|
| Local IP / mask | 192.168.0.1 / 255.255.255.0 |
| DHCP | Enabled |
| Start | 192.168.0.100 |
| Maximum users | 50 (proposed) |

## Wireless settings
| Setting | Value |
|---|---|
| Mode | Mixed |
| SSID | nibm |
| Channel | 1 |
| Broadcast | Enabled |
| Security | WPA2 Enterprise |
| Encryption | AES |
| RADIUS server | 192.168.0.254 |
| RADIUS port | 1645 |
| Shared secret | `<LAB_RADIUS_SECRET>` |
| Key renewal | 3600 seconds |

Save settings. Use a unique disposable lab shared secret matching the AAA server configuration.
