# Creating the Guest Firewall Policy

A step-by-step walkthrough of the firewall policy from [Step 3: Creating an Isolated Guest Network](README.md).

## Goal

The guest network was already isolated from my main network, but guests could still open the UniFi login page at `https://192.168.20.1`. This policy blocks the gateway's login page and SSH for guests while keeping their internet access working.

## Before You Start

- The `Guest` network exists and has **Isolate Network** turned on.
- You are connected to the main network, not the guest Wi-Fi.

These steps were done in UniFi Network 11.1.61. Menu names may differ in other versions.

## Steps

### 1. Open the policy table

Go to **Settings > Policy Engine > Policy Table** and click **Create New Policy**. If asked for a type, choose **Firewall**. Name it `Block Guest to Gateway Admin`.

### 2. Set the source

This is where the traffic comes from.

| Field | Value |
| --- | --- |
| Source Zone | Internal |
| Match by | Network: `Guest` |
| Port | Any |

> **Important:** Select only the `Guest` network. Choosing **Any** would apply the block to the main network too and could lock you out of UniFi.

### 3. Set the action

Choose **Block**.

### 4. Set the destination

This is what the traffic is trying to reach.

| Field | Value |
| --- | --- |
| Destination Zone | Gateway |
| Match by | Any |
| Port | List |

### 5. Create the port list

The **Specific** option accepts only one port, so a list is needed to cover all three:

1. With **List** selected under the destination port, click **New**.
2. Name the list `Gateway Admin Port`.
3. Add each port one at a time:

   | Port | Service |
   | --- | --- |
   | `22` | SSH |
   | `80` | Web login (HTTP) |
   | `443` | Web login (HTTPS) |

4. Click **Create** and confirm the list is selected.
5. Leave **Match Opposite Port** unchecked. It would block every port except these three, including the ones used for DNS and DHCP.

### 6. Set the remaining options

| Field | Value |
| --- | --- |
| IP Version | Both |
| Protocol | TCP |
| Connection State | All |
| Schedule | Always |

Save the policy.

### 7. Test it

Reconnect a phone to the guest Wi-Fi with mobile data and any VPN turned off, then use a private browser tab:

| Test | Expected Result |
| --- | --- |
| Open a website | Loads |
| `https://192.168.20.1` | Blocked |
| `https://192.168.0.1` | Blocked |

Finally, confirm that UniFi still opens from the main network.

## Mistakes to Avoid

My first version of the policy didn't target the right traffic. These were the two problems:

| Mistake | Why It Didn't Work | Fix |
| --- | --- | --- |
| Port list set on the **source** | Devices use a random source port, so the rule wouldn't match | Set the source port to **Any** and put the list on the destination |
| Destination zone set to **External** | External is the internet, not the gateway | Change the destination zone to **Gateway** |
