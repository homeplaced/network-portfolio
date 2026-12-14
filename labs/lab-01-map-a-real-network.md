# Lab 1 — Map a Real Network

**Network+ domains:** Networking Concepts (1.x), Network Operations (3.x)

## The scenario
Your first week as a network technician, your manager asks: "What exactly is on our network, and how is it addressed?" Nobody has a current diagram. Your job is to produce one.

## Why this matters on the job
You cannot troubleshoot or secure a network you cannot see. Documentation — device inventory, IP plan, topology diagram — is the foundation every other task stands on, and it is the first thing a good tech builds at a new site.

## What you'll build
A complete map of a real network you have access to (your home or print shop network): every device, its IP address, how addresses are assigned, and a topology diagram.

## Steps
1. **Inventory.** List every device: router, switches, PCs, printers, phones, smart devices, the laser, the heat press controller — anything with a network connection. Note make/model and how it connects (wired/wireless).
2. **Find the addressing.** Log in to the router's admin page. Record: LAN subnet (e.g., 192.168.1.0/24), gateway address, DHCP range, DNS servers, and any static reservations.
3. **Check each device.** On Windows, run `ipconfig /all` and record IP, mask, gateway, DNS, and MAC address. For devices you can't run commands on, find them in the router's client list.
4. **Build the IP plan.** Make a table: device | IP | static or DHCP | MAC | location. Flag conflicts, mystery devices, and anything using a default password.
5. **Draw the diagram.** Use draw.io (free) or Packet Tracer's logical view. Show the internet connection, router, switches, and each device. Label subnets and key IPs.
6. **Write it up.** One page: what the network looks like, what surprised you, and three improvements you'd recommend (e.g., static IPs for printers, a separate guest Wi-Fi, updated router firmware).

## Verify
- Every device in the router's client list appears in your inventory — no unknowns.
- You can ping the gateway and each critical device from your PC.
- Someone else could rebuild the addressing from your document alone.

## Portfolio artifact
Commit to this repo: the diagram (PNG), the IP plan (table in this file), and your one-page write-up. This is your first portfolio piece — real documentation of a real network.

## What I learned
_(Fill in after completing: what you found, what broke, what you'd do differently.)_

## Lab 1 results — Dec 13, 2026 (home network, discovered without router admin access)

Method: `ipconfig /all`, PowerShell ping sweep of 10.0.0.0/24, then `arp -a`. MAC OUIs identified via the IEEE registry. (MAC addresses partially redacted in this public version.)

**Network:** 10.0.0.0/24 · Gateway 10.0.0.1 (Technicolor/Xfinity) · DNS 75.75.75.75 / 75.75.75.76 (Comcast) · Broadcast 10.0.0.255 · 254 usable hosts

| IP | Device (from MAC OUI / behavior) | Notes |
|----|----------------------------------|-------|
| 10.0.0.1 | Xfinity gateway (Technicolor) | Router/DHCP/DNS relay |
| 10.0.0.55 | My Windows PC | DHCP-assigned |
| 10.0.0.67 | Wush, Inc. device | Smart-home device — to identify |
| 10.0.0.78 | Phone (randomized MAC) | TTL=64, Wi-Fi jitter 5–67ms on ping |
| 10.0.0.103 | Samsung Electronics | TV or mobile device |
| 10.0.0.108 | Phone/tablet (randomized MAC) | Private Wi-Fi address |
| 10.0.0.124 | Lexmark printer | Candidate for a DHCP reservation so it never "disappears" |
| 10.0.0.219 | Roku | Streaming device |
| 10.0.0.228 | Amazon device | Echo / Fire TV / Ring family |

**Observations**
- 9 live hosts found by ping sweep + ARP, without router credentials — discovery works from any endpoint.
- Two devices use randomized (locally administered) MACs — normal for modern phones; identifiable by the second hex digit (2/6/A/E).
- TTL=64 on ping replies indicates a Linux/Android/Apple-family OS (Windows starts at 128) — a quick fingerprinting trick.
- The static 224.x / 239.x / 255.255.255.255 ARP entries are multicast/broadcast groups, not devices.
- Improvement candidates: DHCP reservation for the Lexmark printer; identify the Wush device; document static-vs-DHCP for each host once router access is available.

## What I learned
ARP plus a ping sweep maps a network from the inside with no admin access. The OUI (first half of a MAC) names the manufacturer, randomized MACs are recognizable on sight, and ping TTL/latency patterns fingerprint device types. Subnetting stopped being abstract: 255.255.255.0 = /24 = 254 hosts is now tied to a network I can see.
