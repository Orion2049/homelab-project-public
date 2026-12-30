# Step 7: Setting Up Proxmox Node 2
 
How I added a second Proxmox server to the lab, using what I learned from the first one.
 
## Overview
 
The second node is an **HP Elite Mini 800 G9**, named `pve1` in Proxmox. It has a faster processor and more memory than [Node 1](../04-proxmox-node-1/README.md), which gives the lab room to run more VMs and containers.
 
This install was simpler than the first. The server VLAN, address plan, and firewall policy from [Step 6](../06-server-vlan/README.md) were already in place, so the node got its permanent address from the start.
 
## Node Details
 
| Item | Details |
| --- | --- |
| **Node name** | `pve1` |
| **Proxmox version** | Proxmox VE 9.3.1 |
| **CPU** | Intel Core i7-12700 (12 cores, 20 threads) |
| **RAM** | 32 GB DDR5-4800 (one of two slots used) |
| **Storage** | 256 GB SK hynix BC711 NVMe SSD |
| **IP address** | `192.168.30.11` |
| **Web interface** | `https://192.168.30.11:8006` |
 
## Setup
 
### 1. Prepare the switch port
 
In UniFi Network, I opened the **Ports** tab, selected **port 3** on the Switch Ultra, and set **Native VLAN / Network** to `Servers (30)`. Then I connected the node to that port.
 
This is temporary. I plan to move both nodes to their own switch, a UniFi Switch Flex Mini 2.5G, when it arrives.
 
### 2. Configure the BIOS
 
I pressed **F10** at startup to open the BIOS, then changed these settings:
 
| Setting | Changed To |
| --- | --- |
| Fast Boot | Disabled |
| Network (PXE) Boot | Disabled |
| Secure Boot | Disabled |
| Boot Order | Bootable USB drive first |
 
### 3. Install Proxmox
 
1. I booted from the same USB installer I used for Node 1.
2. Selected **Install Proxmox VE (Graphical)** from the menu.
3. Followed the prompts to install Proxmox on the NVMe drive.
 
On the network screen, I filled in:
 
| Field | Value |
| --- | --- |
| Hostname | `pve1.local` |
| IP Address (CIDR) | `192.168.30.11/24` |
| Gateway | `192.168.30.1` |
| DNS Server | `192.168.30.1` |
 
### 4. Switch to the no-subscription repository
 
I followed the same steps as [Node 1](../04-proxmox-node-1/README.md) so the node can download updates without a subscription.
 
## Verification
 
From the node's shell, I confirmed the hardware and network settings:
 
```bash
lscpu | grep "Model name"
free -h
lsblk -d -o NAME,SIZE,TRAN,MODEL
ip -br addr show vmbr0
```
 
The output matched the expected hardware, and `vmbr0` was **UP** with the address `192.168.30.11/24`.
 
> **Note:** I had already verified the hardware in the Windows install the PC came with, but I like to double-check everything.
 
## What Carried Over
 
Because I had already designed the network around a server VLAN, I didn't need any extra setup for:
 
- **Firewall:** the policy that blocks servers from my home devices applies to the whole `Servers` network, including new nodes.
- **Remote access:** the Tailscale subnet router on Node 1 already shares `192.168.30.0/24`, so Node 2 is reachable remotely without installing Tailscale on it.
