# Lab 3 — VLANs: Segmenting a Business Network

**Network+ domains:** Network Implementation (2.x), Network Security (4.x)

## The scenario
The small office from Lab 2 grows: now they have an office team, a warehouse team, and guest Wi-Fi visitors. The owner wants guests online but nowhere near the office PCs or the printer with payroll on it.

## Why this matters on the job
Segmentation is how businesses keep traffic separated for security and performance. VLANs are asked about in nearly every network job interview — and now you'll have built them, not just read about them.

## What you'll build (extend Lab 2)
- VLAN 10 OFFICE (192.168.10.0/24), VLAN 20 WAREHOUSE (192.168.20.0/24), VLAN 30 GUEST (192.168.30.0/24)
- Router-on-a-stick: one trunk from switch to router, subinterfaces per VLAN
- DHCP pool per VLAN

## Steps
1. On the switch: create VLANs 10/20/30 with names. Assign ports: office PCs → VLAN 10, warehouse PCs → VLAN 20, guest devices → VLAN 30.
2. Configure the switch port to the router as a trunk: `switchport mode trunk`.
3. On the router, create subinterfaces (g0/0.10, .20, .30), each with `encapsulation dot1Q <vlan>` and the .1 address of its subnet.
4. Add a DHCP pool for each subnet.
5. Verify each PC gets an address in its own VLAN's range.

## Verify
- Office PC pings warehouse PC (inter-VLAN routing works).
- Office PC pings its gateway and the printer.
- `show vlan brief` and `show interfaces trunk` on the switch show your configuration.

## Think like a tech
Right now guests can still reach office PCs — routing connects everything. Real segmentation adds access control lists (ACLs) to block guest → office traffic. That's your stretch goal: write an ACL denying VLAN 30 from reaching 192.168.10.0/24, apply it, and prove guests can still reach the internet gateway but not the office.

## Portfolio artifact
Updated .pkt, `show vlan brief` output, and a short write-up explaining *why* the business wanted segmentation — interviewers love the why more than the commands.

## What I learned
_(Fill in after completing.)_
