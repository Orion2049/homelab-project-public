# My Homelab

Welcome to my homelab! This repository is the living documentation of my homelab: its configurations, projects, and lessons learned along the way.

The goal is to get hands-on experience with a wide range of technologies and self-hosted services. Deploying applications, managing infrastructure, and trying new tools here gives me a place to learn, tinker, and push my technical skills further.

## Servers

Two compact micro form factor PCs, each running [Proxmox VE](https://www.proxmox.com/en/proxmox-virtual-environment/overview), an open-source virtualization platform for hosting virtual machines and Linux containers. They form a two-node cluster, with a Raspberry Pi 4 as a QDevice that provides a third vote.

### HP EliteDesk 800 G5 Mini - Proxmox Node 1

| Component | Details |
| --- | --- |
| **CPU** | Intel Core i5-9600T (6 cores, 6 threads) |
| **GPU** | Intel UHD Graphics (integrated) |
| **RAM** | 16 GB (1x 16 GB) Samsung DDR4-2133 SODIMM |
| **Storage** | 500 GB Crucial MX500 SATA SSD |
| **Motherboard** | HP OEM |

### HP Elite Mini 800 G9 - Proxmox Node 2

| Component | Details |
| --- | --- |
| **CPU** | Intel Core i7-12700 (12 cores, 20 threads) |
| **GPU** | Intel UHD Graphics 770 (integrated) |
| **RAM** | 32 GB (1x 32 GB) Samsung DDR5-4800 SODIMM |
| **Storage** | 256 GB SK hynix BC711 NVMe SSD |
| **Motherboard** | HP OEM |

## Hardware

The network devices that connect and secure the lab, listed from the internet connection inward, plus supporting hardware.

| Device | Role | Key Specs |
| --- | --- | --- |
| **Verizon Internet Gateway** (WNC-CR200A) | Internet gateway and router | 5G/LTE home internet, Wi-Fi 6E |
| **UniFi Cloud Gateway Ultra** (UCG-Ultra) | Firewall and router | 2.5 GbE WAN, 4x 1 GbE LAN, up to 1 Gbps IDS/IPS |
| **UniFi Switch Ultra** (USW-Ultra) | Layer 2 PoE switch | 8x 1 GbE ports, 7 with PoE+ output |
| **UniFi Switch Flex Mini 2.5G** (USW-Flex-2.5G-5) | Dedicated server switch | 5x 2.5 GbE ports |
| **UniFi U7 Pro** (U7-Pro) | Wireless access point | Wi-Fi 7, tri-band (2.4/5/6 GHz), 2.5 GbE uplink |
| **Raspberry Pi 4** | Cluster QDevice | Raspberry Pi OS Lite, 128 GB microSD |
| **GeeekPi Mini Server Rack** | Server rack | 23.22" H x 11.02" W x 10.23" D |

## Build Guide

| Step | Guide | What It Covers |
| --- | --- | --- |
| 1 | [Bridging Verizon Home Internet to UniFi](01-verizon-unifi-bridge/README.md) | Passing the ISP connection through to my own firewall and router |
| 2 | [Setting Up the UniFi U7 Pro Access Point](02-unifi-access-point/README.md) | Wi-Fi 7 coverage, static addressing, and the network's IP plan |
| 3 | [Creating an Isolated Guest Network](03-guest-network/README.md) | Guest VLAN, network isolation, and a firewall policy with test results |
| 4 | [Setting Up Proxmox Node 1](04-proxmox-node-1/README.md) | BIOS settings, Proxmox installation, update repositories, and moving the node to a static IP |
| 5 | [Remote Access with Tailscale](05-tailscale/README.md) | Secure remote access through a subnet router, with network troubleshooting |
| 6 | [Moving Servers to a Dedicated VLAN](06-server-vlan/README.md) | Server VLAN, a one-way firewall policy, and before-and-after testing |
| 7 | [Setting Up Proxmox Node 2](07-proxmox-node-2/README.md) | Adding a second server to the existing VLAN, firewall, and remote access setup |
| 8 | [Building a Proxmox Cluster with a Raspberry Pi QDevice](08-proxmox-cluster/README.md) | Two-node cluster, a third vote for quorum, and failure testing |
