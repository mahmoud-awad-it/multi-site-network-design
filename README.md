# Multi-Site Network Design (Cisco Packet Tracer)

A network design exercise for a head office (HQ) and two branches (Giza and Alexandria), built and documented in Cisco Packet Tracer. This is a practice/lab design, not a live network.

![Topology](topology.png)

## Design
- 3 sites: Giza, HQ, Alexandria. Each site has a router, a multilayer switch (L3) and an access switch with two VLANs (10 and 20).
- Router-to-router links and redundant router-to-L3-switch links, all /30.
- OSPF on all routers so the routes update after a link failure.
- Full IP addressing plan (WAN links, redundant links, VLAN gateways 192.168.10.0/24 to 192.168.60.0/24) is in the PDF.

## Python automation (design only)
The document describes the planned logic: connect over SSH (Netmiko), check interface status, and apply a backup routing policy when a link goes down. This is written as a design. The only code in my possession for this is a small simulation script, kept in a separate repo: https://github.com/mahmoud-awad-it/link-monitor-simulation-practice

## Files
- [Network_Design_Document.pdf](Network_Design_Document.pdf): topology, addressing plan, routing strategy, automation logic.

## Tools
Cisco Packet Tracer, OSPF, VLANs, Python (design stage).

Author: Mahmoud Awad El Shahat, Network Security and IT Infrastructure graduate, Egypt.

Contact: awadmahmoud5040@gmail.com | https://linkedin.com/in/mahmoudawadelshahat
