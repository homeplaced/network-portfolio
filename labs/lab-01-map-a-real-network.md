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
