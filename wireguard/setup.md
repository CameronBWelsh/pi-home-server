# WireGuard Setup

## Prerequisites
- Raspberry Pi 3A+ with Raspberry Pi OS Lite
- Static IP configured
- Pi-hole installed and running
- SSH access

## Installation
Installed WireGuard directly from the Raspberry Pi OS package repository using the command:
sudo apt install wireguard -y

## Key Generation
Generated server public and private keys using WireGuard's key gen tool

## Server Configuration
Created thw WireGuard server config file at /etc/wireguard/wg0.conf

Config contents:
```
[Interface]
Address = 10.8.0.1/24
ListenPort = 51820
PrivateKey = supersecretprivatekey

PostUp = iptables -A FORWARD -i wg0 -j ACCEPT; iptables -t nat -A POSTROUTING -o eth0 -j MASQUERADE
PostDown = iptables -D FORWARD -i wg0 -j ACCEPT; iptables -t nat -D POSTROUTING -o eth0 -j MASQUERADE
```
Enabled IP forwarding so the PI can pass packets between tje VPN and home network
## Port Forwarding

## Verification

## Troubleshooting