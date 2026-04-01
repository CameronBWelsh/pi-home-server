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
Created the WireGuard server config file

Config contents:
```
[Interface]
Address = 10.8.0.1/24
ListenPort = 51820
PrivateKey = supersecretprivatekey

PostUp = iptables -A FORWARD -i wg0 -j ACCEPT; iptables -t nat -A POSTROUTING -o eth0 -j MASQUERADE
PostDown = iptables -D FORWARD -i wg0 -j ACCEPT; iptables -t nat -D POSTROUTING -o eth0 -j MASQUERADE
```
Also enabled IP forwarding so the PI can pass packets between the VPN and home network

## Client Configurations
### Phone
Created WireGuard config file for my phone

Config contents:
```
[Interface]
PrivateKey = anothersupersecretprivatekey
Address = 10.8.0.2/24
DNS = 10.0.0.150

[Peer]
PublicKey = publickey
Endpoint = publicIP
AllowedIPs = 0.0.0.0/0
PersistentKeepalive = 25
```

### Laptop
Created WireGuard config file for my Macbook

Config contents:

## Port Forwarding
Set up port forwarding on my router using Xfinity app to forward incoming UDP traffic on port 51820 to my Pi at 10.0.0.150

## Verification
- WireGuard service confirmed to be running with 'sudo wg'
- Listening on port 51820
- Phone connected successfully through WireGuard tunnel
- Pi-hole dashboard accessible over tunnel

## Troubleshooting