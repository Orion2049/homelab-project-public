# Step 8: Building a Proxmox Cluster with a Raspberry Pi QDevice

How I joined my two Proxmox nodes into one cluster and used a Raspberry Pi to keep it running if a node goes down.

## Overview

A cluster lets me manage both nodes from one web interface and move VMs between them. To prevent conflicting changes, a Proxmox cluster only works normally while more than half of its votes are online, which is called **quorum**.

With only two nodes, losing either one means losing quorum, and the remaining node can't start or change VMs. I solved this with a **Raspberry Pi 4** running as a **QDevice**, a small service that adds a third vote without being a full Proxmox node.

| Device | Role | Address | Votes |
| --- | --- | --- | --- |
| `pve0` | Proxmox Node 1 | `192.168.30.10` | 1 |
| `pve1` | Proxmox Node 2 | `192.168.30.11` | 1 |
| `qdevice-pi` | Raspberry Pi 4 QDevice | `192.168.30.15` | 1 |

```mermaid
flowchart TD
    G[UniFi Cloud Gateway Ultra] -- "Port 2 to port 5" --> S[UniFi Switch Flex Mini 2.5G]
    S -- Port 3 --> A[pve0]
    S -- Port 4 --> B[pve1]
    S -- Port 2 --> Q[qdevice-pi]
```

## Setup

### 1. Move the nodes to a dedicated switch

My **UniFi Switch Flex Mini 2.5G** arrived, so I moved the servers off the shared switch. I connected it to port 2 on the Cloud Gateway Ultra, adopted it in UniFi Network, and gave it the static IP `192.168.0.4`.

| Flex Mini Port | Connects To | Native VLAN / Network |
| --- | --- | --- |
| 2 | `qdevice-pi` | `Servers (30)` |
| 3 | `pve0` | `Servers (30)` |
| 4 | `pve1` | `Servers (30)` |
| 5 | Cloud Gateway Ultra | Default, with tagged VLANs allowed |

Port 5 is a **trunk**: it carries both the main network, used to manage the switch, and the server VLAN. This keeps the switch's management address off the network my servers use.

### 2. Prepare the Raspberry Pi

I used Raspberry Pi Imager to write **Raspberry Pi OS Lite (64-bit)** to a 128 GB SanDisk Ultra microSD card, with the hostname `qdevice-pi` and SSH enabled. The Pi came from a reseller with a microSD card from around 2019, but I wanted something newer. 128 GB is overkill for this, but it's what I had on hand.

After connecting over SSH, I turned off Wi-Fi so the Pi only uses the server VLAN, then gave it a static IP:

```bash
sudo nmcli radio wifi off
sudo nmcli con mod "Wired connection 1" ipv4.method manual ipv4.addresses 192.168.30.15/24 ipv4.gateway 192.168.30.1 ipv4.dns 192.168.30.1
sudo reboot
```

Then I installed the service that provides the extra vote:

```bash
sudo apt update && sudo apt full-upgrade -y
sudo apt install -y corosync-qnetd
```

### 3. Create the cluster

A node must be empty to join a cluster, so I first confirmed that `pve1` had no VMs or containers and that both nodes ran the same Proxmox version.

1. On `pve0`, I went to **Datacenter > Cluster > Create Cluster** and named it `homelab`.
2. I copied the **Join Information** from `pve0`.
3. On `pve1`, I selected **Join Cluster**, pasted the information, and entered the root password for `pve0`.
4. I set **Link 0** to `192.168.30.11`, the address of `pve1`, and joined the cluster. The peer address stays as `192.168.30.10`, which is `pve0`.

### 4. Add the QDevice

The setup needs root SSH access to the Pi once, so I enabled it temporarily on the Pi:

```bash
sudo passwd root
echo "PermitRootLogin yes" | sudo tee /etc/ssh/sshd_config.d/00-qdevice.conf
sudo systemctl restart ssh
```

I installed the QDevice package on both Proxmox nodes:

```bash
apt update && apt install -y corosync-qdevice
```

Then I ran the setup from `pve0`:

```bash
pvecm qdevice setup 192.168.30.15
```

Once it worked, I turned off root login and locked the account on the Pi:

```bash
sudo rm /etc/ssh/sshd_config.d/00-qdevice.conf
sudo passwd -l root
sudo systemctl restart ssh
```

## Testing

I checked the votes with `pvecm status` at each stage.

**Two nodes only:** the cluster had 2 votes and needed both, so losing either node would have stopped it.

![Cluster status with two votes](images/cluster-two-votes.png)

**With the QDevice:** the cluster had 3 votes and still needed only 2.

![Cluster status with three votes and the QDevice](images/cluster-three-votes.png)

**With `pve1` shut down:** the cluster kept quorum (**Quorate: Yes**) with 2 of 3 votes.

![Cluster status with one node offline and quorum maintained](images/cluster-node-offline.png)

When I turned `pve1` back on, it rejoined the cluster on its own and the total returned to 3 votes.

## Limitations

The cluster stays manageable when a node fails, but VMs on the failed node don't restart on the other one automatically. That requires shared or replicated storage, which I may add later.
