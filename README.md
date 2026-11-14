# NET330: Enterprise Networking

Lab journals from an enterprise networking course centered on Cisco routing and switching. Work was done on physical Cisco hardware and in Packet Tracer. Labs build on each other over the semester, starting with basic device configuration and ending with multi-site enterprise designs connected over BGP. Each week's folder has a writeup covering the design, the configuration, and the verification steps. Packet Tracer (`.pkt`) files are included where available.

Course in progress.

## Contents

| Week | Lab | Topics |
|---|---|---|
| Week 1 | Resetting a Cisco Device | Password recovery and factory reset on Catalyst switches / routers |
| [Week 2](./Week2) | Physical Router Build & School Network Design | Hands-on router configuration, subnetting a `/16` for a multi-department school |
| [Week 3](./Week3) | DHCP Server | Centralized DHCP across multiple subnets, IP helper / relay |
| [Week 4](./Week4) | Small Enterprise Network | Three-site hospital network with multilayer switches at distribution and inter-VLAN routing |
| [Week 5](./Week5) | Community Healthcare Network | Layered design for a healthcare facility with a 3650 multilayer switch as the router, VLANs, and DHCP relay |
| [Week 6](./Week6) | NAT | Static NAT, PAT, and a combined border-router NAT scenario |
| [Week 8](./Week8) | OSPF | Dynamic routing across four Cisco 2911 routers |
| [Week 9](./Week9) | Build-a-Network Challenge | Two-office company (Burlington ↔ Montreal) over a T1 serial link with OSPF, then extended with **BGP** peering to other organizations |
| [Week 10](./Week10) | Access Control Lists | Standard and extended named ACLs to restrict traffic between LANs, servers, and the ISP |

## Skills Practiced

- IPv4 addressing and VLSM subnet design
- VLANs, trunking, and inter-VLAN routing on multilayer switches
- DHCP and DHCP relay
- Static NAT and PAT
- Dynamic routing with OSPF and BGP
- Standard and extended ACLs
- Layered enterprise and multi-site network design
- Cisco IOS CLI on physical hardware and Packet Tracer
