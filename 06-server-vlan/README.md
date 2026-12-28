# Step 6: Moving Servers to a Dedicated VLAN

How I separated my servers from my home devices and proved that the separation works.

## Overview

My Proxmox node shared a network with my PC, phone, and other home devices. If a server were ever compromised, nothing would stop an attacker from reaching everything else. I moved it to its own **VLAN** and added a firewall policy that works in one direction: my home devices can reach the servers, but the servers can't start connections to my home devices.

I did this before adding more nodes. If I were to go with a cluster, which I'm still considering, changing a node's IP address later would take extra steps.

```mermaid
flowchart LR
    D[Default network<br/>Home devices] -- Allowed --> S[Servers<br/>VLAN 30]
    S -- "New connections blocked" --x D
    S -- Allowed --> I[Internet]
    G[Guest<br/>VLAN 20] -- Blocked --x S
```

## Network Design

| Network | VLAN | Subnet |
| --- | --- | --- |
| Default | Untagged | `192.168.0.0/24` |
| Guest | 20 | `192.168.20.0/24` |
| **Servers** | 30 | `192.168.30.0/24` |

Address plan for the `Servers` network:

| Range | Purpose |
| --- | --- |
| `192.168.30.10` - `192.168.30.19` | Proxmox nodes |
| `192.168.30.20` - `192.168.30.99` | VMs and containers with static addresses |
| `192.168.30.100` - `192.168.30.254` | DHCP |

## Setup

### 1. Create the network

In UniFi Network, go to **Settings > Networks > Create New**:

| Setting | Value |
| --- | --- |
| Name | `Servers` |
| Zone | Internal |
| IPv4 Address | `192.168.30.1/24` |
| VLAN ID | `30` |
| Isolate Network | Off, so my PC can still reach the servers |
| Allow Internet Access | On |
| DHCP Range | `192.168.30.100` - `192.168.30.254` |

### 2. Assign the VLAN to a port

In the **Ports** tab, select **port 2** on the Switch Ultra and set **Native VLAN / Network** to `Servers (30)`. Any device plugged into that port joins the VLAN.

This is a temporary setup while I wait on a [UniFi Switch Flex Mini 2.5G](https://store.ui.com/us/en/products/usw-flex-2-5g-5), which will be a separate physical switch just for my nodes. The risk of sharing a switch until then is minimal, since the VLAN keeps the traffic separate and the server is still in testing.

### 3. Move the Proxmox node

1. In **System > Hosts**, change the node's address to `192.168.30.10`.
2. In **System > Network**, set `vmbr0` to `192.168.30.10/24` with the gateway `192.168.30.1`. Don't click **Apply Configuration**, because it would disconnect the node before its cable is moved.
3. Shut down the node, move its cable to **port 2** on the Switch Ultra, and turn it back on. Proxmox applies the saved change when it starts.
4. Open `https://192.168.30.10:8006`.

### 4. Update Tailscale

The subnet router from [Step 5](../05-tailscale/README.md) only shared my main network, so I added the new one:

```bash
tailscale set --advertise-routes=192.168.0.0/24,192.168.30.0/24
```

Then I approved the new route in the Tailscale admin console. I kept the original route so I can still open the UniFi gateway remotely.

### 5. Block servers from the main network

A new VLAN can reach other internal networks by default. In **Settings > Policy Engine > Policy Table**, I created this policy:

| Field | Value |
| --- | --- |
| Name | `Block Servers to Default` |
| Source | Internal zone, `Servers` network, any port |
| Action | Block |
| Destination | Internal zone, `Default` network, any port |
| Protocol | All |
| Connection State | Custom: **New** only |

**Connection State** is what makes the rule one-way. It only blocks connections that a server starts, so servers can still reply when I connect to them.

For the full walkthrough, see [Creating the Server Firewall Policy](server-firewall-policy.md).

## Testing

I pinged the access point on my main network from the Proxmox node, before and after adding the policy.

**Before:** every ping was answered.

**After:** every ping was blocked.

I also confirmed that everything else still behaved as expected:

| Test | Result |
| --- | --- |
| Proxmox node reaches the internet | Works |
| Open Proxmox from my PC | Works |
| Open Proxmox from the guest Wi-Fi | Blocked |
| Open Proxmox remotely through Tailscale | Works |
| Open the UniFi gateway remotely through Tailscale | Works |
