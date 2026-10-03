# NET-330 Lab 5-1: Community Healthcare Network
 
**Packet Tracer file:** [NET-330-Lab-5-1.pkt](NET-330-Lab-5-1.pkt)
 
## Overview
 
In this lab I designed and built a small enterprise network in Packet Tracer for a community healthcare facility. The network uses a single distribution area with three layers:
 
- **Border/Distribution:** a 3650 multilayer switch acting as the router
- **Core:** three 2960 switches
- **Edge:** three 2960 switches
Each user group gets its own VLAN. DHCP and DNS are handled by servers in the data center, and I also completed the bonus work: South Wing, Counseling Center, and a web server.
 
## Subnet Plan
 
The base network was 10.20.0.0/16. I used VLSM and assigned the largest subnets first, which keeps the address space tight with no gaps:
 
- The 300-host VLANs each got a /23 (510 usable).
- The 150-host VLANs each got a /24 (254 usable).

| VLAN | Name | Network | Subnet Mask | Host Range | Gateway | DHCP Pool |
| --- | --- | --- | --- | --- | --- | --- |
| 10 | Clinic | 10.20.0.0/23 | 255.255.254.0 | 10.20.0.1 - 10.20.1.254 | 10.20.0.1 | 10.20.0.11 - 10.20.1.254 |
| 20 | Visitor | 10.20.2.0/23 | 255.255.254.0 | 10.20.2.1 - 10.20.3.254 | 10.20.2.1 | 10.20.2.11 - 10.20.3.254 |
| 30 | Office | 10.20.4.0/23 | 255.255.254.0 | 10.20.4.1 - 10.20.5.254 | 10.20.4.1 | 10.20.4.11 - 10.20.5.254 |
| 1 | Default | 10.20.6.0/24 | 255.255.255.0 | 10.20.6.1 - 10.20.6.254 | 10.20.6.1 | Static (servers) |
| 40 | Counseling | 10.20.7.0/24 | 255.255.255.0 | 10.20.7.1 - 10.20.7.254 | 10.20.7.1 | 10.20.7.11 - 10.20.7.254 |
 
The servers were given static addresses in VLAN 1:
 
- DHCP-Server: 10.20.6.10
- DNS-Server: 10.20.6.11
- Web-Server: 10.20.6.12
## Topology
 
I placed the 3650 at the top as Hospital-Router, which handles both the border and distribution roles. Below it are three cores: North-Core, South-Core, and Data-Center-Core.
 
- **North-Core** connects to the North-Wing edge switch.
- **South-Core** connects to both South-Wing and Counseling-Center.
- **Data-Center-Core** connects the DHCP, DNS, and web servers.
The 3650 has no power supply by default, so I had to add the AC power module in the Physical tab before any of its ports would come up.
 
Packet Tracer Workspace:

<img width="1938" height="724" alt="image" src="https://github.com/user-attachments/assets/08c8022f-eecd-4b66-a3de-da4306e7d453" />
 
## Hospital-Router Configuration
 
I enabled IP routing, created the VLANs, and gave each VLAN an SVI to act as its default gateway. Each client VLAN also got an `ip helper-address` pointing to the DHCP server. This is needed because DHCP requests are broadcasts and won't cross VLANs on their own. VLAN 1 needed `no shutdown` since it is down by default.
 
```
ip routing
vlan 10
 name Clinic
vlan 20
 name Visitor
vlan 30
 name Office
vlan 40
 name Counseling
 
interface vlan 1
 ip address 10.20.6.1 255.255.255.0
 no shutdown
interface vlan 10
 ip address 10.20.0.1 255.255.254.0
 ip helper-address 10.20.6.10
interface vlan 20
 ip address 10.20.2.1 255.255.254.0
 ip helper-address 10.20.6.10
interface vlan 30
 ip address 10.20.4.1 255.255.254.0
 ip helper-address 10.20.6.10
interface vlan 40
 ip address 10.20.7.1 255.255.255.0
 ip helper-address 10.20.6.10
 
interface range gi1/0/1 - 2
 switchport trunk encapsulation dot1q
 switchport mode trunk
```
 
Gi1/0/1 and Gi1/0/2 are trunks to North-Core and South-Core. Gi1/0/3 goes to Data-Center-Core and was left as a default access port in VLAN 1.
 
## Core Switches
 
North-Core and South-Core only pass traffic between the router and the edge, so they just needed the VLANs and trunk ports.
 
```
vlan 10
 name Clinic
vlan 20
 name Visitor
vlan 30
 name Office
vlan 40
 name Counseling
interface range gi0/1 - 2
 switchport mode trunk
```
 
South-Core also needed Fa0/24 set as a trunk for the link to Counseling-Center.
 
Data-Center-Core only uses VLAN 1, so it needed nothing beyond a hostname.
 
## Edge Switches
 
North-Wing and South-Wing use the same port layout:
 
- Fa0/1-6: Clinic (VLAN 10)
- Fa0/7-10: Visitor (VLAN 20)
- Fa0/11-16: Office (VLAN 30)
- Gi0/1: trunk to the core
```
interface range fa0/1 - 6
 switchport mode access
 switchport access vlan 10
interface range fa0/7 - 10
 switchport mode access
 switchport access vlan 20
interface range fa0/11 - 16
 switchport mode access
 switchport access vlan 30
interface gi0/1
 switchport mode trunk
```
 
On each wing, I connected one PC to Fa0/1, one to Fa0/7, and one to Fa0/11, so each wing has a client in all three VLANs.
 
Counseling-Center has Fa0/1-6 in VLAN 40 and a trunk on Gi0/1.
 
## DHCP Server
 
The DHCP server was set statically to 10.20.6.10 with a gateway of 10.20.6.1. I turned the DHCP service on and created a pool for each client VLAN. The default serverPool can't be deleted, so I set it to valid VLAN 1 values.
 
| Pool | Default Gateway | DNS Server | Start IP | Subnet Mask | Max Users |
| --- | --- | --- | --- | --- | --- |
| Clinic | 10.20.0.1 | 10.20.6.11 | 10.20.0.11 | 255.255.254.0 | 500 |
| Visitor | 10.20.2.1 | 10.20.6.11 | 10.20.2.11 | 255.255.254.0 | 500 |
| Office | 10.20.4.1 | 10.20.6.11 | 10.20.4.11 | 255.255.254.0 | 500 |
| Counseling | 10.20.7.1 | 10.20.6.11 | 10.20.7.11 | 255.255.255.0 | 244 |
 
The server picks the correct pool by matching the gateway address the router forwards the request from. Because of this, the gateway in each pool has to match its SVI exactly.
 
<img width="943" height="634" alt="image" src="https://github.com/user-attachments/assets/7d57b423-ccaa-454b-813f-c784a2547c83" />
 
## Clients and Testing
 
I set every PC to DHCP. Each one pulled an address from the subnet matching the VLAN of the port it was plugged into.
 
<img width="696" height="309" alt="image" src="https://github.com/user-attachments/assets/bd0eca4f-8107-4d09-b399-84b3bdfe51fd" />

Pinging between PCs on different VLANs:

<img width="1425" height="558" alt="image" src="https://github.com/user-attachments/assets/39107b48-27b1-4d7d-b01b-d449aa1b2950" />
 
## DNS Server
 
The DNS server was set statically to 10.20.6.11, and I turned the DNS service on. I created A records for each server:
 
| Name | Type | Address |
| --- | --- | --- |
| ns.twelve.com | A | 10.20.6.11 |
| dhcp.twelve.com | A | 10.20.6.10 |
| web.twelve.com | A | 10.20.6.12 |
 
The DHCP pools already hand out 10.20.6.11 as the DNS server, so clients could resolve names right away. I tested this with `nslookup` and by pinging the servers by name.

DNS Records:

<img width="701" height="406" alt="image" src="https://github.com/user-attachments/assets/7afdfae9-bd63-41a8-b935-550d016f2058" />

DNS Resolution:

<img width="487" height="505" alt="image" src="https://github.com/user-attachments/assets/e6c4d507-c1b8-4267-bb2a-d6a23f58f680" />

## Bonus
 
### South Wing and Counseling Center
 
South-Wing was configured the same way as North-Wing. Counseling-Center connects to South-Core and uses VLAN 40. Its PCs received 10.20.7.x addresses and could ping clients in the other wings.
 
<img width="701" height="337" alt="image" src="https://github.com/user-attachments/assets/a0e4b3be-0fcb-470f-b99c-64b63fb89322" />

<img width="1232" height="366" alt="image" src="https://github.com/user-attachments/assets/becff2b9-5a27-48b1-b412-a2cdbd3aa772" />

### Web Server
 
I added a web server at 10.20.6.12 with HTTP/HTTPS enabled, along with an A record for web.twelve.com. Browsing to http://web.twelve.com from a client loaded the page.
 
<img width="698" height="350" alt="image" src="https://github.com/user-attachments/assets/bad42890-b51b-43cd-b033-1afa6340b6c0" />
