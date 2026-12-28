# Step 1: Bridging Verizon Home Internet to UniFi

How my ISP-provided gateway hands its internet connection to my own firewall and router.

## Overview

The **Verizon Internet Gateway (WNC-CR200A)** is the main source of internet for my homelab. It was provided by my ISP and connects over Verizon's cellular network, so no internet line runs into it. The only cable it needs to get online is its AC power adapter.

I wanted my **UniFi Cloud Gateway Ultra (UCG-Ultra)** to run the network instead of the ISP device, so I needed to bridge the two and build the rest of the lab from there.

```mermaid
flowchart LR
    A[Verizon cellular network] -. wireless .-> B[Verizon Internet Gateway<br/>WNC-CR200A]
    B -- "Ethernet: LAN2 to WAN" --> C[UniFi Cloud Gateway Ultra<br/>UCG-Ultra]
    C --> D[Homelab network]
```

## Why Bridge?

By default, the Verizon gateway acts as a router. Placing the UniFi gateway behind it means two routers each translate addresses, known as **double NAT**, which can complicate port forwarding, VPNs, and troubleshooting.

Verizon's bridge setting is called **IP Passthrough**. It passes the address assigned by Verizon's network to the UniFi gateway, leaving one device in charge of routing, firewall rules, and Wi-Fi.

## Setup

1. Sign in to the Verizon gateway's admin page and select **Advanced**.
2. Go to **Network Settings > Network Connections > Network (Home/Office) > Settings**.
3. Under **Bridge**, check **IP Passthrough** and save the changes.
4. Wait for the gateway to reboot and its LED to turn solid green.
5. Run an Ethernet cable from the Verizon gateway's **LAN2** port to the **WAN** port on the UCG-Ultra.
6. In UniFi Network, check that the WAN connection is online and that its IP address comes from Verizon, not from the Verizon gateway's private range.

## Good to Know

- IP Passthrough turns off the Verizon gateway's Wi-Fi, so wireless coverage has to come from a separate access point. In my lab, that is the UniFi U7 Pro.
- Only the **LAN2** port provides internet access in this mode.
- To get back into the Verizon gateway, run an Ethernet cable from its **LAN1** port to a PC and open the default address, `192.168.1.1`, in a browser.
- To undo the bridge, sign in that way and uncheck **IP Passthrough**.

## Limitation: No Static IP

Verizon does not offer static IP addresses on its home internet plans; they are limited to business accounts. The public IP is assigned by Verizon's network, so it can change whenever the gateway restarts, and no setting on either device can lock it in.

This only affects the public address. The UniFi gateway manages the local network, so homelab devices can still keep fixed local IPs.

For remote access, there are two common ways to work around a changing public IP:

- **VPN or tunnel service** (such as Tailscale or Cloudflare Tunnel): works regardless of the public IP and needs no open ports. I went with **Tailscale** for this homelab, which I'll cover in a separate doc.
- **Dynamic DNS:** keeps a hostname pointed at the current address, but only works if Verizon assigns a true public IP rather than one shared through carrier-grade NAT (CGNAT).

## Reference

- [Verizon: Configure IP Passthrough / Bridge Mode](https://www.verizon.com/support/knowledge-base-301824/)
