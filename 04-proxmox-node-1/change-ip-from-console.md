# Changing the Proxmox IP Address from the Console

How to change or repair a Proxmox node's IP address when the web interface can't be reached. This is a companion to [Step 4: Setting Up Proxmox Node 1](README.md).

## When to Use This

If the node has a wrong IP address, the web interface may be unreachable, so the change has to be made on the machine itself. I used this method on my node in the past, before the address change covered in Step 4.

These steps are for a **standalone node**. Changing the IP of a node in a cluster requires extra steps.

## Before You Start

- Connect a monitor and keyboard to the server and log in as `root`.
- Choose an address outside the DHCP range. My node uses `192.168.0.10`.

## Steps

### 1. Check the current address

```bash
ip -br addr
```

Look for `vmbr0`, the Linux Bridge that holds the node's IP address.

### 2. Update the network configuration

Back up the file, then open it:

```bash
cp /etc/network/interfaces /root/interfaces.bak
nano /etc/network/interfaces
```

In the `vmbr0` section, set the `address` and `gateway`:

```
auto vmbr0
iface vmbr0 inet static
        address 192.168.0.10/24
        gateway 192.168.0.1
```

Leave the other lines in that section unchanged, especially `bridge-ports`, which must match the name of the physical network port.

Press **Ctrl + S** to save and **Ctrl + X** to exit.

### 3. Update the hosts file

Proxmox uses this file to match its hostname to its IP address, so both files need the same address.

```bash
nano /etc/hosts
```

Replace the old address and keep the hostname as it is:

```
192.168.0.10 pve0.local pve0
```

Save and exit the same way.

### 4. Check DNS

This is only needed if the subnet or DNS server changed.

```bash
cat /etc/resolv.conf
```

The `nameserver` line should point to a working DNS server. Mine is the UniFi gateway, `192.168.0.1`.

### 5. Reboot

```bash
reboot
```

## Verification

1. Check that the welcome message on the server's screen shows the new address.
2. Log in and confirm that both commands return the new address:

   ```bash
   ip -br addr show vmbr0
   hostname --ip-address
   ```

3. From another device, open `https://192.168.0.10:8006`.

## Troubleshooting

| Problem | What to Check |
| --- | --- |
| Web interface doesn't load | The address in the browser starts with `https://` and ends with `:8006` |
| Node can't reach the network | The gateway, the `/24` after the address, and the `bridge-ports` name |
| Old address still appears | `/etc/hosts` still contains the old address |
| Changes made things worse | Restore the backup with `cp /root/interfaces.bak /etc/network/interfaces`, then reboot |
