# Step 5: Remote Access with Tailscale

How I reach my homelab from anywhere without opening ports or needing a static public IP.

## Overview

My ISP doesn't provide a static IP on home plans, as covered in [Step 1](../01-verizon-unifi-bridge/README.md), so I needed remote access that doesn't depend on my public address. **Tailscale** solves this by creating a private, encrypted network between my devices.

I installed it on one machine, the Proxmox node `pve0`, and set that up as a **subnet router**. It passes traffic between Tailscale and my home network, so I can reach Proxmox and other local devices without installing Tailscale on each one.

```mermaid
flowchart LR
    A[Laptop or phone<br/>with Tailscale] -- Encrypted tunnel --> B[pve0<br/>Subnet router]
    B --> C[Proxmox web interface<br/>192.168.0.10]
    B --> D[Other devices<br/>192.168.0.0/24]
```

## Setup

All commands are run from the node's shell in Proxmox. The node should already be using the no-subscription repository from [Step 4](../04-proxmox-node-1/README.md).

### 1. Install Tailscale

```bash
curl -fsSL https://tailscale.com/install.sh | sh
tailscale up
```

Tailscale displays a login link. Copy and paste it into a new browser window, then sign in to add the node to the Tailscale network.

### 2. Start Tailscale at boot

I wanted Tailscale to start automatically whenever the node reboots. Otherwise, a reboot while I'm away from home could cut off my remote access until I could start it manually.

```bash
systemctl enable --now tailscaled
systemctl status tailscaled
```

The status should show **enabled** and **active (running)**. Tailscale also saves the login, so there is no need to run `tailscale up` again after a reboot.

### 3. Turn on IP forwarding

This lets the node pass traffic between Tailscale and the home network.

```bash
echo 'net.ipv4.ip_forward = 1' > /etc/sysctl.d/99-tailscale.conf
echo 'net.ipv6.conf.all.forwarding = 1' >> /etc/sysctl.d/99-tailscale.conf
sysctl -p /etc/sysctl.d/99-tailscale.conf
```

### 4. Advertise the home network

This tells Tailscale that the node can reach my home network, so my other Tailscale devices know to send that traffic through it.

Tailscale provides this command in its admin console. On the [Machines page](https://login.tailscale.com/admin/machines), open the menu next to the device and select **Set up subnet router**. The page shows the command with an example range, `10.0.0.0/24`, which I replaced with my own network range before running it on the node:

```bash
tailscale set --advertise-routes=192.168.0.0/24
```

`192.168.0.0/24` covers every device on my main home network, from `192.168.0.1` to `192.168.0.254`.

### 5. Approve the route

Tailscale doesn't use a new route until it is approved:

1. Return to the **Set up subnet router** page. Once the node is advertising, the route appears under **Approve your subnet routes**.
2. Approve `192.168.0.0/24`.

To change it later, open the menu next to `pve0` on the **Machines** page and select **Edit route settings**.

### 6. Disable key expiry

By default, Tailscale requires each device to sign in again after a set period, usually 180 days. If that happened to `pve0` while I was away, I would lose access to the whole homelab.

On the **Machines** page, open the menu next to `pve0` and select **Disable key expiry**. I only did this for the server. My other devices keep their expiry because they are easy to sign in to again.

### 7. Test it

1. Disconnect a laptop or phone from the home Wi-Fi and use another connection, such as a mobile hotspot.
2. Connect to Tailscale.
3. Open `https://192.168.0.10:8006`. The Proxmox login page should load using its normal local address.

**Result:** The login page loaded from outside my home network, which confirmed that the subnet router works.

> **Note:** Windows, macOS, iOS, and Android devices use approved routes automatically. Linux devices need `tailscale set --accept-routes` first.

## Security

- No ports are open to the internet. Only devices signed in to my Tailscale network can connect.
- The subnet router makes the whole `192.168.0.0/24` network reachable from Tailscale, so access should be limited to trusted devices.
- The guest network from [Step 3](../03-guest-network/README.md) isn't advertised, so it isn't reachable through Tailscale.

## Challenges

The install first failed with `could not resolve host`. It looked like a DNS problem, but testing one layer at a time turned up two separate issues:

| Symptom | Cause | Fix |
| --- | --- | --- |
| `Destination Host Unreachable` when pinging `8.8.8.8` | The gateway was set to `192.168.1.1`, but my network uses `192.168.0.1` | Corrected the gateway on `vmbr0` in **System > Network** |
| `8.8.8.8` replied, but `google.com` failed with `Temporary failure in name resolution` | The node had no working DNS server | Set the DNS servers to `1.1.1.1` and `8.8.8.8` in **System > DNS** |

**Lesson learned:** ping the gateway first, then a public IP address, then a domain name. The first one that fails shows where the problem is.
