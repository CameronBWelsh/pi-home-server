# Raspberry Pi Home Server
A self-hosted home server built for learning Linux administration, networking, and system configuration.

## Overview
This project documents configuring a Raspberry Pi 3A+ as a home server. The goal is to host network services and gain some experience in Linux system admin and networking.

## Components
**Hardware**
- Raspberry Pi 3 Model A+

**Operating System**
- Raspberry Pi OS Lite (32-bit)

**Network**
- Wi-Fi
- Static IP configured via nmcli

**Services**
- (planned) Pi-hole
- (planned) WireGuard VPN
- (planned) Hosting backend of a website

## Project Goals
- Deploy Pi-hole for ad blocking on my home network
- Configure WireGuard for secure remote access
- Gain experience with networking, including concepts like DNS and VPNs
- Host and deploy the back end of a personal web project
- Learn and use docker containers to run applications on the Pi

## Setup
1. Flashed Raspberry Pi OS Lite via Raspberry Pi Imager
2. Enabled SSH during OS config
3. Connected the Pi to my home Wi-Fi
4. SSH'd into the Pi with my laptop
5. Configured a static IP using nmcli