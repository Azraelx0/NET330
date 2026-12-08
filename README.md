# NET330: Enterprise Networking

Lab journals from an enterprise networking course centered on Cisco routing and switching. Work was done on physical Cisco hardware and in Packet Tracer. The labs build on each other over the semester, starting with basic device configuration and working up to multi-site enterprise designs with OSPF, BGP, NAT, IPv6, and site-to-site VPNs. The course wrapped up with a final project that pulls most of it together into one hospital network.

Each week's folder has a writeup covering the design, the configuration, and the verification steps. Packet Tracer (`.pkt`) files are included where available.

**Status:** Course complete.

## Final Project: Hospital Network Design

[Final Project Writeup](./Final/Final.md)

A full network for a medical center with a three-building main campus and two remote community hospitals connected through an ISP. Built in two parts in a single Packet Tracer file:

- **Part 1:** VLSM subnet plan for `172.16.0.0/16`, VLANs trunked across buildings, multilayer switches doing inter-VLAN routing, and OSPF with MD5 authentication across the main campus
- **Part 2:** Centralized DHCP with relay at every site, default routing through the ISP, static NAT for a public web server, and PAT for all workstations

## Contents

| Week | Lab | Topics |
|---|---|---|
| [Week 1](./Week1%20) | Resetting a Cisco Device | Password recovery and factory reset on Catalyst switches and routers |
| [Week 2](./Week2) | Physical Router Build & School Network Design | Hands-on router configuration, subnetting a `/16` for a multi-department school |
| [Week 3](./Week3%20) | DHCP Server | Centralized DHCP across multiple subnets, IP helper / relay |
| [Week 4](./Week4) | Small Enterprise Network | Three-site hospital network with multilayer switches at distribution, inter-VLAN routing, and an OSPF backbone |
| [Week 5](./Week5) | Community Healthcare Network | Layered design for a healthcare facility with a multilayer switch as the router, VLANs, DHCP relay, and DNS |
| [Week 6](./Week6) | NAT | Static NAT, PAT, and a combined border router NAT scenario |
| [Week 8](./Week8) | OSPF | Dynamic routing across four Cisco 2911 routers |
| [Week 9](./Week9) | Build-a-Network Challenge | Two-office company (Burlington ↔ Montreal) over a T1 serial link with OSPF, then extended with **BGP** peering to two ISPs and other organizations |
| [Week 10](./Week10) | Access Control Lists | Standard and extended named ACLs to restrict traffic between LANs, servers, and the ISP, plus VTY line restrictions |
| [Week 11](./Week11) | IPv6 | IPv6 addressing between two colleges over an ISP, SLAAC on hosts, and RIPng for routing |
| [Week 13](./Week13) | IPsec VPN | Site-to-site IPsec tunnel between two colleges across an ISP using IKE Phase 1 / Phase 2, transform sets, and crypto maps |
| [Final](./Final) | Hospital Network Design | Multi-site enterprise design with VLANs, OSPF authentication, DHCP relay, ISP routing, static NAT, and PAT |

## Skills Practiced

- IPv4 addressing and VLSM subnet design
- VLANs, trunking, and inter-VLAN routing on multilayer switches
- DHCP and DHCP relay
- Static NAT and PAT
- Dynamic routing with OSPF (including MD5 authentication) and BGP
- Standard and extended ACLs
- IPv6 addressing, SLAAC, and RIPng
- Site-to-site IPsec VPNs
- Layered enterprise and multi-site network design
- Cisco IOS CLI on physical hardware and Packet Tracer
- Troubleshooting with `show` commands, pings, and routing tables
