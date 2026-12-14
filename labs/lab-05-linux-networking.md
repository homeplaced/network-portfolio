# Lab 5 — Linux Networking Toolkit

**Network+ domains:** Network Operations (3.x), Network Troubleshooting (5.x)

## The scenario
Half the servers you'll ever touch run Linux, and they rarely have a mouse. This lab builds the command-line toolkit for inspecting and fixing network problems on Linux — the same commands used in NOCs and data centers every day.

## Why this matters on the job
You already hold Linux Essentials; this turns that theory into working skill. Linux fluency plus networking is exactly the combination AI-infrastructure and data-center roles ask for.

## Setup
Use a Linux VM (VirtualBox + Ubuntu Server, free), WSL2 on Windows, or a Raspberry Pi if you have one. Any of them works.

## The toolkit — run each, record what it shows
1. `ip a` — interfaces and addresses. Find your IP, MAC, and whether the link is up.
2. `ip route` — routing table. Identify your default gateway line.
3. `ping` and `traceroute` — reachability and path. Traceroute your gateway, then 8.8.8.8, and explain each hop.
4. `ss -tulpn` — listening ports and services. What's running on your machine right now?
5. `dig` / `nslookup` — DNS lookups. Resolve a hostname, then query a specific DNS server and compare.
6. `curl -I https://example.com` — HTTP headers. Prove web connectivity at the application layer.
7. `journalctl` / `dmesg` — logs. Find a network-related event and explain it.

## Build something real
1. Install OpenSSH server; connect to your Linux box from your Windows PC with `ssh`. Key-based login as a stretch goal.
2. Serve a simple web page (Python's `http.server` or nginx) and load it from another device on your network.
3. Break DNS on purpose (point resolv.conf at a dead server), observe the failure pattern, then fix it. Compare with Ticket 3 in Lab 4.

## Portfolio artifact
A command cheat-sheet in your own words (what each command showed on *your* system), a screenshot of your SSH session and web page, and the DNS break/fix write-up.

## What I learned
_(Fill in after completing.)_
