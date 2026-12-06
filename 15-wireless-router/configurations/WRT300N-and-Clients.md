# WRT300N and client GUI configuration

Connect Internet port to ISP Gi0/0, switch and management PC to LAN ports. Set management PC to DHCP and browse to http://192.168.0.1 in the isolated simulator. Use the simulator's local administration credentials and change defaults where supported.

## Setup > Basic Setup

| Setting | Value |
|---|---|
| Internet type | Static IP |
| WAN IP / mask | 203.189.72.1 / 255.255.255.0 |
| WAN gateway | 203.189.72.2 |
| LAN IP / mask | 192.168.0.1 / 255.255.255.0 |
| DHCP | Enabled |
| Start | 192.168.0.100 |
| Maximum users | 50 (proposed) |
| Operating mode | Gateway/NAT |

Save settings.

## Wireless > Basic Wireless Settings / Wireless Security

| Setting | Value |
|---|---|
| Mode | Mixed |
| SSID | dotnet |
| Broadcast | Enabled |
| Channel | 1 (2.412 GHz) |
| Security | WPA2 Personal |
| Encryption | AES |
| Passphrase | `<LAB_WIFI_PSK>` |

Save settings. Set wired PC4, PC5 and management PC to DHCP. Install compatible laptop wireless adapter with power off. Connect laptop through Desktop > PC Wireless > Connect; configure smartphone Wireless0 directly. Use matching WPA2-PSK/AES settings and DHCP on both clients.
