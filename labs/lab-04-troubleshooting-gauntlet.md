# Lab 4 — Troubleshooting Gauntlet

**Network+ domains:** Network Troubleshooting (5.x — 24% of the exam)

## The scenario
Five support tickets land in your queue. Each is a real failure mode you will meet on the job. For each one: identify the problem, form a theory, test it, fix it, verify, and document — the CompTIA troubleshooting methodology, which is also just how good techs work.

## Why this matters on the job
Troubleshooting is the job. "Turn it off and back on" is a guess; a method is a skill. This lab turns five common failures into muscle memory and produces ticket write-ups that prove you can do the work.

## The tickets (build each in Packet Tracer or break Lab 2/3)
1. **"One PC has no internet, everyone else is fine."** (Bad cable/port or wrong VLAN — check link lights, swap ports, check VLAN assignment.)
2. **"New PC gets a 169.254 address."** (DHCP failure — pool exhausted, server down, or relay missing. Check `show ip dhcp binding` and pool ranges.)
3. **"We can reach local devices but not the internet."** (Gateway or DNS problem — ping the gateway, ping 8.8.8.8, then ping a hostname. The pattern of what fails tells you which layer is broken.)
4. **"Printer worked yesterday, gone today."** (IP conflict or address change — check for duplicate IPs, confirm the printer's static address, verify with ping and ARP.)
5. **"Everything is slow since the new switch went in."** (Duplex mismatch or a loop — check interface errors, spanning-tree state, and speed/duplex settings.)

## For each ticket, write
- **Symptoms:** what the user reported, what you observed
- **Theory:** what you suspected and why
- **Tests:** the commands you ran (`ping`, `tracert`, `ipconfig`, `show` commands) and what they showed
- **Fix:** the change you made
- **Verification:** how you proved it was fixed
- **Root cause:** why it happened, and how to prevent it next time

## Portfolio artifact
Five ticket write-ups in this file. This is the single most convincing portfolio piece you can show an employer: it reads like real work because it is.

## Ticket write-ups
_(Add one section per ticket as you complete them.)_
