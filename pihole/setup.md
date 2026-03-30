# Pi-hole Setup

## Prerequisites
- Raspberry Pi 3A+ with Raspberry Pi OS Lite
- Static IP configured
- SSH access from desktop pc or Macbook

## Installation
Installed Pi-hole using the official install script:
curl -sSL https://install.pi-hole.net | bash

Installer options selected:
- Upstream DNS: Cloudflare (for the lack of tracking compared to Google)
- Blocklist: StevenBlack's Unified Hosts List
- Web admin interface: Enabled
- Query logging: Enabled
- Privacy mode: 0 (Show everything)

## Configuration

### DNS Configuration
Configured the DNS server on my desktop pc and Macbook to be the IP of my Raspberry Pi

## Verification
- Admin dashboard accessible
- 2 active clients visible (pc and Macbook)
- Query log showing requests from both devices
- Query log showing blocked requests

## Troubleshooting