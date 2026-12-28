# Step 2: Setting Up the UniFi U7 Pro Access Point
 
How I added Wi-Fi to the homelab and gave the network hardware predictable addresses.
 
## Overview
 
[Step 1](../01-verizon-unifi-bridge/README.md) turned off the Wi-Fi on the Verizon gateway, so the lab needed its own wireless coverage. The **UniFi U7 Pro** now provides it. The access point connects to the **UniFi Switch Ultra**, which supplies both data and power over a single Ethernet cable (PoE), and is managed through the **UniFi Cloud Gateway Ultra**. The switch itself is powered by a **54V 210W power adapter**.
 
```mermaid
flowchart LR
    A[UniFi Cloud Gateway Ultra<br/>192.168.0.1] -- "Gateway port 1" --> B[UniFi Switch Ultra<br/>192.168.0.2]
    B -- "Switch port 1 (PoE)" --> C[UniFi U7 Pro<br/>192.168.0.3]
    C -. "Wi-Fi 7" .-> D[Wireless devices]
```
 
## IP Addressing
 
By default, the DHCP range covered `192.168.0.6` to `192.168.0.254`, which left only four free addresses for static devices. I moved the start of the range to `.50` to make room for network hardware and servers.
 
| Range | Purpose |
| --- | --- |
| `192.168.0.1` - `192.168.0.9` | Network hardware |
| `192.168.0.10` - `192.168.0.49` | Servers, VMs, and containers |
| `192.168.0.50` - `192.168.0.254` | DHCP for all other devices |
 
The network hardware uses these static addresses:
 
| Device | Address |
| --- | --- |
| UniFi Cloud Gateway Ultra | `192.168.0.1` |
| UniFi Switch Ultra | `192.168.0.2` |
| UniFi U7 Pro | `192.168.0.3` |
 
I chose static because network hardware should always be easy to find. Fixed addresses simplify troubleshooting and don't depend on DHCP, and keeping them outside the DHCP range prevents address conflicts.
 
## Setup
 
1. Power the Switch Ultra with its 54V 210W adapter and connect it to **port 1** on the Cloud Gateway Ultra.
2. Connect the U7 Pro to **port 1** on the Switch Ultra, which powers it over PoE.
3. In UniFi Network, open **UniFi Devices** and adopt the access point.
4. In the network's settings, turn off **Auto-Scale Network** and set the DHCP range to start at `192.168.0.50`.
5. Open the U7 Pro's **Settings > IP Settings**, choose **Static**, and enter:
 
   | Field | Value |
   | --- | --- |
   | IP Address | `192.168.0.3` |
   | Subnet Mask | `255.255.255.0` |
   | Gateway | `192.168.0.1` |
   | Preferred DNS | `192.168.0.1` |
 
6. Repeat for the Switch Ultra using `192.168.0.2`.
7. Create the Wi-Fi network with the settings below.
8. Confirm that both devices show as online and that a wireless device can reach the internet.
 
## Wi-Fi Configuration
 
| Setting | Value | Why |
| --- | --- | --- |
| **Networks** | One | Keeps the setup simple |
| **Bands** | 2.4, 5, and 6 GHz | Range for older devices, speed for newer ones |
| **Security** | WPA2/WPA3 | Supports older devices while newer ones use WPA3, which 6 GHz requires |
| **Channels** | Auto | Lets UniFi choose the channels |
 
A second Wi-Fi network for guests is added in [Step 3](../03-guest-network/README.md).
 
