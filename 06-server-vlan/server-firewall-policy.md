# Creating the Server Firewall Policy

A step-by-step walkthrough of the firewall policy from [Step 6: Moving Servers to a Dedicated VLAN](README.md).

## Goal

Let my home devices reach the servers, but stop the servers from starting connections to my home devices. If a server were compromised, this would keep an attacker from using it to reach the rest of my network.

| From | To | Result |
| --- | --- | --- |
| Default (home devices) | Servers | Allowed |
| Servers | Default (home devices) | Blocked |
| Servers | Internet | Allowed |

## Before You Start

- The `Servers` network (VLAN 30) exists, and the Proxmox node is on it.
- From the node's shell, confirm that it can reach the main network. This is the "before" result:

  ```bash
  ping -c 3 192.168.0.3
  ```

These steps were done in UniFi Network 11.1.61. Menu names may differ in other versions.

## Steps

### 1. Open the policy table

Go to **Settings > Policy Engine > Policy Table** and click **Create New Policy**. If asked for a type, choose **Firewall**. Name it `Block Servers to Default`.

### 2. Set the source

This is where the traffic comes from.

| Field | Value |
| --- | --- |
| Source Zone | Internal |
| Match by | Network: `Servers` |
| Port | Any |

### 3. Set the action

Choose **Block**.

### 4. Set the destination

This is what the traffic is trying to reach.

| Field | Value |
| --- | --- |
| Destination Zone | Internal |
| Match by | Network: `Default` |
| Port | Any |

### 5. Set the connection state

Under **Connection State**, choose **Custom** and select only **New**.

| State | Meaning | Blocked? |
| --- | --- | --- |
| **New** | A server is starting a connection | Yes |
| **Established** / **Related** | A server is replying to a connection I started | No |

This is what makes the policy one-way.

### 6. Set the remaining options

| Field | Value |
| --- | --- |
| IP Version | Both |
| Protocol | All |
| Schedule | Always |

Save the policy.

### 7. Test it

From the node's shell:

```bash
ping -c 3 192.168.0.3
ping -c 3 1.1.1.1
```

| Test | Expected Result |
| --- | --- |
| Ping the main network (`192.168.0.3`) | 100% packet loss |
| Ping the internet (`1.1.1.1`) | Replies |
| Open `https://192.168.30.10:8006` from a PC on the main network | Loads |

## Common Pitfalls

| Pitfall | What Happens |
| --- | --- |
| **Connection State** left on **All** | Replies from the servers may be blocked too, which can cut off access to Proxmox |
| Source and destination reversed | Home devices are blocked from the servers instead |
| Source set to **Any** | The policy applies to every internal network, not just the servers |
