# Lab 2 — Small Office Network in Packet Tracer

**Network+ domains:** Network Implementation (2.x), Networking Concepts (1.x)

## The scenario
A small business with 8 employees is moving into a new office. They need wired internet for all desks, a shared printer, and addresses assigned automatically so nobody has to configure anything by hand.

## Why this matters on the job
This is the bread-and-butter build: switch, router, DHCP, and verification. Almost every network job involves some version of "connect these devices and make sure they can talk."

## What you'll build (Packet Tracer)
- 1 router (2911 or similar), 1 switch (2960), 4 PCs, 1 printer, 1 server
- Network: 192.168.10.0/24. Router gateway .1, server static .10, printer static .20, DHCP pool .100–.150 for PCs

## Steps
1. Place devices and cable them: router → switch → PCs/printer/server. Use straight-through copper.
2. Configure the router interface: `ip address 192.168.10.1 255.255.255.0`, `no shutdown`.
3. Configure DHCP on the router:
   - `ip dhcp pool OFFICE`
   - `network 192.168.10.0 255.255.255.0`
   - `default-router 192.168.10.1`
   - `dns-server 8.8.8.8`
   - Exclude static addresses: `ip dhcp excluded-address 192.168.10.1 192.168.10.99`
4. Set static IPs on the server (.10) and printer (.20). Set PCs to DHCP.
5. Save configs: `copy running-config startup-config` on router and switch.

## Verify
- Each PC shows an address in .100–.150 (`ipconfig`).
- From a PC: ping the gateway (.1), the server (.10), the printer (.20), and another PC. All should reply.
- `show ip dhcp binding` on the router lists your PCs.

## Break it on purpose (then fix it)
- Shut down the router interface. Watch pings fail. This is what "the internet is down" looks like from the inside — now you know the symptom pattern.
- Remove the DHCP pool. Renew a PC's address. Note the APIPA address (169.254.x.x) — recognizing APIPA instantly is a real help-desk superpower.

## Portfolio artifact
Save the .pkt file, export a screenshot of successful pings, and write 5–10 lines: what you built, one thing that didn't work first try, and how you fixed it.

## What I learned
_(Fill in after completing.)_
