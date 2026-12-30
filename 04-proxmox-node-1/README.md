# Step 4: Setting Up Proxmox Node 1

How I set up my first virtualization server and gave it a permanent address on the network.

## Overview

**Proxmox VE** runs directly on my **HP EliteDesk 800 G5 Mini** and turns it into a server that can host multiple virtual machines (VMs) and Linux containers. It is managed from a web page, so the mini PC doesn't need its own monitor or keyboard for everyday use.

The node is named `pve0` in Proxmox.

> **Update:** The node now uses `192.168.30.10`, after I moved it to a dedicated server VLAN in [Step 6](../06-server-vlan/README.md). This page shows the original setup.

## Node Details

| Item | Details |
| --- | --- |
| **Node name** | `pve0` |
| **Proxmox version** | Proxmox VE 9.3.1 |
| **CPU** | Intel Core i5-9600T (6 cores, 2.30 GHz) |
| **RAM** | 16 GB DDR4 |
| **Storage** | 500 GB Crucial MX500 SSD |
| **IP address** | `192.168.0.10` |
| **Web interface** | `https://192.168.0.10:8006` |

## Installation

### 1. Create the installer

Download the **Proxmox VE 9.3 ISO Installer** from the [Proxmox downloads page](https://www.proxmox.com/en/downloads). I used [Rufus](https://rufus.ie) to write it to a USB drive and make it bootable.

### 2. Configure the BIOS

Turn on the EliteDesk and press **F10** to open the BIOS. Then change these settings:

| Location | Setting | Change To |
| --- | --- | --- |
| **Advanced > Boot Options** | Fast Boot | Disabled |
| **Advanced > Boot Options** | Network (PXE) Boot | Disabled |
| **Advanced > Boot Options** | Boot Order | Move the bootable USB drive to first |
| **Advanced > Secure Boot Configuration** | Configure Legacy Support and Secure Boot | Legacy Support Enable and Secure Boot Disable |

### 3. Install Proxmox

1. Save the BIOS changes and boot from the installer drive.
2. Select **Install Proxmox VE (Graphical)** from the menu.
3. Follow the prompts to install Proxmox on the SSD.

On the network screen, I filled in:

| Field | Value |
| --- | --- |
| Hostname | `pve0.local` |
| IP Address (CIDR) | `192.168.0.10/24` |
| Gateway | `192.168.0.1` |
| DNS Server | `192.168.0.1` |

> **Note:** The table shows the final values. During setup, I originally entered `192.168.0.60` as the IP address and `192.168.1.1` as the gateway, and corrected both later.

### 4. Switch to the no-subscription repository

A new Proxmox install uses the Enterprise repositories, which require a paid subscription and cause update errors without one.

1. Select the node and go to **Updates > Repositories**.
2. Disable the two `enterprise.proxmox.com` repositories (`pve` and `ceph`).
3. Click **Add** and choose **No-Subscription**.
4. Open the node's **Shell**, run `apt update`, and confirm there are no errors.

## Assigning a Static IP

During installation, I gave the node the address `192.168.0.60`. Because that address is inside the DHCP range, the gateway could have assigned it to another device and caused a conflict.

A DHCP reservation would have solved this, but I wanted to keep my servers and network hardware out of the DHCP range entirely. I moved the node to `192.168.0.10`, within the range I set aside for servers in [Step 2](../02-unifi-access-point/README.md).

1. From the Command Prompt on my Windows desktop, I pinged the new address to make sure nothing else was using it. No reply means the address is likely free.

   ```cmd
   ping 192.168.0.10
   ```

2. In the Proxmox web interface, select the node and go to **System > Hosts**. Change the old address to the new one and save:

   ```
   192.168.0.10 pve0.local pve0
   ```

3. Go to **System > Network**, edit `vmbr0` (Linux Bridge), and set:

   | Field | Value |
   | --- | --- |
   | IPv4/CIDR | `192.168.0.10/24` |
   | Gateway (IPv4) | `192.168.0.1` |

4. Reboot the node to apply the change.
5. Open `https://192.168.0.10:8006` to confirm that it works.

> **Tip:** Don't skip the **Hosts** file. The web interface can still load with the old address in it, but Proxmox uses that file to look up its own address, so a mismatch can cause problems later.

If the web interface can't be reached, see [Changing the Proxmox IP Address from the Console](change-ip-from-console.md).

## Verification

I confirmed the change from the node's shell:

```bash
ip -br addr show vmbr0
```

`vmbr0` shows as **UP** with the address `192.168.0.10/24`.
