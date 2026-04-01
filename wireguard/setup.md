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

PostUp = iptables -A FORWARD -i wg0 -j ACCEPT; iptables -t nat -A POSTROUTING -o wlan0 -j MASQUERADE
PostDown = iptables -D FORWARD -i wg0 -j ACCEPT; iptables -t nat -D POSTROUTING -o wlan0 -j MASQUERADE

[Peer]
PublicKey = superpublickey
AllowedIPs = 10.8.0.2/32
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
### Tunnel Connection
- WireGuard service confirmed to be running with 'sudo wg'
- Listening on port 51820

### Traffic Routing
Confirmed that network is being routed through the Pi by running 'sudo wg', which showed peer and recent handshake. Tested away from home with cellular data and web pages loaded while VPN was up using WireGuard app.

## Troubleshooting
After the tunnel was initially setup I tried testing it away from home to find that nothing was loading when the VPN was active. I used the command 'sudo tcpdump -i wg0' to assess the traffic coming from my phone once I got home, which showed the traffic was not giving a response after being received. I then ran 'sudo iptables -t nat -L POSTROUTING -n -v', which showed the MASQUERADE rule had 0 packets, which confirmed it was never triggered. Lastly, I ran 'ip link show', where I realized there was only wlan0 and not eth0, because I had forgot that the whole time my Pi was running on Wiifi and I had my eth0 in my config file. So, I just switched eth0 to wlan0 in my config file and that was it.