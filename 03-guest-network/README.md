# Step 3: Creating an Isolated Guest Network
 
How I gave visitors internet access without giving them access to my homelab.
 
## Overview
 
Until now, every device shared one network, so anyone on my Wi-Fi could reach the Proxmox server and the UniFi gateway's login page. I added a separate guest Wi-Fi network on its own **VLAN**, then used isolation and a firewall policy to limit it to internet access only.
 
```mermaid
flowchart LR
    G[Guest Wi-Fi<br/>VLAN 20] --> GW[UniFi Cloud Gateway Ultra]
    GW -- Allowed --> I[Internet]
    GW -- Blocked --> L[Main network<br/>Proxmox, switch, access point]
    G -- "Blocked: ports 22, 80, 443" --x A[Gateway login page and SSH]
```
 
## Network Design
 
| Network | VLAN | Subnet | Access |
| --- | --- | --- | --- |
| **Default** | Untagged | `192.168.0.0/24` | Full access |
| **Guest** | 20 | `192.168.20.0/24` | Internet only |
 
The VLAN ID matches the third number of the subnet, which makes the network easy to recognize from an IP address.
 
## Setup
 
### 1. Create the network
 
In UniFi Network, go to **Settings > Networks > Create New**:
 
| Setting | Value |
| --- | --- |
| Name | `Guest` |
| Zone | Internal |
| IPv4 Address | `192.168.20.1/24` |
| VLAN ID | `20` |
| Isolate Network | On |
| Allow Internet Access | On |
| DHCP Range | `192.168.20.6` - `192.168.20.254` |
| DHCP Guarding | On, trusting `192.168.20.1` |
 
**Isolate Network** is the key setting. A VLAN separates traffic, but UniFi lets internal networks reach each other by default. DHCP Guarding also stops a guest device from acting as a fake DHCP server.
 
### 2. Create the guest Wi-Fi
 
In **Settings > WiFi**, create a new Wi-Fi network with its own password:
 
| Setting | Value |
| --- | --- |
| Network | `Guest` |
| Application | Standard |
| Security | WPA2/WPA3 |
| Client Device Isolation | On, so guests can't reach each other's devices |
 
### 3. Protect the gateway
 
Isolation blocked guests from the main network, but they could still open the gateway's login page. In **Policy Engine > Policy Table**, I added a firewall policy to close that gap:
 
| Field | Value |
| --- | --- |
| Name | `Block Guest to Gateway Admin` |
| Source | Internal zone, `Guest` network, any port |
| Action | Block |
| Destination | Gateway zone, ports `22`, `80`, and `443` |
| Protocol | TCP |
 
Only the SSH and web login ports are blocked. Guests still need the gateway for DHCP and DNS, so blocking all traffic to it would break their connection.
 
For the full walkthrough, see [Creating the Guest Firewall Policy](firewall-policy.md).
 
## Testing
 
I tested from a phone connected to the guest Wi-Fi:
 
| Test | Result |
| --- | --- |
| Open a website | Loads |
| Open Proxmox on the main network | Blocked |
| Open the gateway login page at `192.168.20.1` | Blocked |
| Open the gateway login page at `192.168.0.1` | Blocked |
 
Both UniFi and Proxmox remain accessible from the main network.
 
## Challenges
 
- **Hotspot zone:** I first tried UniFi's Hotspot zone, which is designed for guests. It replaced the normal Wi-Fi password with a landing page, which wasn't what I wanted at home, so I used the Internal zone with **Isolate Network** instead.
- **Gateway access:** Testing showed that isolation alone still left the gateway's login page open to guests. The firewall policy above fixed it.
