# NET-330 Final Project: Hospital Network Design

## Overview

For the final project I designed a network for a new medical center. The organization has a main campus with three buildings (East, Central, and West) plus two remote community hospitals (North and South) that connect through an ISP. The project is split into two parts, and both are built in the same Packet Tracer file.

- **Part 1:** Subnet the private address space, build the topology, set up VLANs and trunks, and get OSPF with authentication running across the main campus.
- **Part 2:** DHCP, routing through the ISP, static NAT, and PAT. (Covered further down.)

Only the main campus is fully configured in Part 1. North and South are placed in the topology so they're ready for Part 2.

### Topology

**Main Campus**
- **Main-Border** (Cisco 2911): connects the campus to the ISP
- **Main-Core** (Cisco 2960): ties the three distribution switches and the border router together
- **Main-Central-Dist, Main-West-Dist, Main-East-Dist** (Cisco 3560): one multilayer switch per building that handles routing
- **Edge switches** (Cisco 2960): one each in East and West, and two in Central (one for building users and one for the Data Center)

**Remote Sites**
- **North-Border-Dist** and **South-Border-Dist** (Cisco 3560): each one acts as the border router and distribution switch for its site
- **North-Edge** and **South-Edge** (Cisco 2960)

**ISP** (Cisco 2911): stands in for the internet

Final topology after Part 2:

<img width="2423" height="932" alt="image" src="https://github.com/user-attachments/assets/a886c32d-ca76-4f31-bdb9-7be7dd66cd69" />

## Completed PKT File

[Final Project Packet Tracer File](<NET-330-Final.pkt>)

---

# Part 1

Topology at the end of Part 1. The main campus is fully built, and North and South are placed but not connected yet.

<img width="1537" height="685" alt="image" src="https://github.com/user-attachments/assets/1a85046a-5086-448e-b8bb-e1ed62fb0148" />

## IP Addressing

All internal networks use the private range `172.16.0.0/16`. I used VLSM and created the biggest subnets first so nothing would overlap. Each VLAN got the smallest subnet that still fits the number of IPs it needs:

- 600 IPs needs a /22 (1022 usable)
- 400 IPs needs a /23 (510 usable)
- 150 IPs needs a /24 (254 usable)

### Subnet / VLAN Table

| Site | VLAN ID | VLAN Name | Network Address | Subnet Mask | Default Gateway |
|---|---|---|---|---|---|
| Main | 10 | Clinic | 172.16.0.0 /22 | 255.255.252.0 | 172.16.0.1 (Central) |
| Main | 20 | Guest | 172.16.4.0 /22 | 255.255.252.0 | 172.16.4.1 (Central) |
| Main | 30 | BldgControl | 172.16.8.0 /23 | 255.255.254.0 | 172.16.8.1 (Central) |
| Main | 100 | Backbone | 172.16.10.0 /24 | 255.255.255.0 | N/A (router to router links) |
| Main-East | 40 | Psych | 172.16.11.0 /24 | 255.255.255.0 | 172.16.11.1 (East) |
| Main-West | 50 | Counseling | 172.16.12.0 /24 | 255.255.255.0 | 172.16.12.1 (West) |
| Main-Central DC | 60 | Production | 172.16.13.0 /24 | 255.255.255.0 | 172.16.13.1 (Central) |
| Main-Central DC | 70 | Development | 172.16.14.0 /24 | 255.255.255.0 | 172.16.14.1 (Central) |
| Main-Central DC | 80 | HealthRecords | 172.16.15.0 /24 | 255.255.255.0 | 172.16.15.1 (Central) |
| South | 110 | Clinic | 172.16.16.0 /24 | 255.255.255.0 | 172.16.16.1 |
| South | 120 | Guest | 172.16.17.0 /24 | 255.255.255.0 | 172.16.17.1 |
| South | 130 | BldgControl | 172.16.18.0 /24 | 255.255.255.0 | 172.16.18.1 |
| North | 210 | Clinic | 172.16.19.0 /24 | 255.255.255.0 | 172.16.19.1 |
| North | 220 | Guest | 172.16.20.0 /24 | 255.255.255.0 | 172.16.20.1 |
| North | 230 | BldgControl | 172.16.21.0 /24 | 255.255.255.0 | 172.16.21.1 |

### Backbone and Public Addresses

Every IP can only be used once, so each router on the Backbone VLAN got its own address.

| Device | Interface | IP Address | Purpose |
|---|---|---|---|
| Main-Border | G0/0 | 172.16.10.1 /24 | Backbone (to Main-Core) |
| Main-Central-Dist | VLAN 100 | 172.16.10.2 /24 | Backbone |
| Main-West-Dist | VLAN 100 | 172.16.10.3 /24 | Backbone |
| Main-East-Dist | VLAN 100 | 172.16.10.4 /24 | Backbone |
| Main-Border | G0/1 | 152.16.10.1 /24 | Public link to ISP |
| ISP | G0/0 | 152.16.10.2 /24 | Public link to Main |
| ISP | Loopback0 | 8.8.8.8 /32 | Pretend internet host for testing |

### How the Design Works

The Clinic, Guest, and Building Control VLANs are shared across all three buildings. They're carried at layer 2 over trunk links back to Central, and **Central is the only gateway for them**. East and West just pass those VLANs through. The only things East and West route themselves are their own local VLAN (Psych in East, Counseling in West) and the Backbone.

The Backbone VLAN (100) is what the three distribution switches and the border router use to talk to each other. OSPF runs over it so every building learns about every other building's networks.

## Cabling

I used **Copper Straight-Through** between different kinds of devices (router to switch, PC to switch) and **Copper Cross-Over** between the same kind (switch to switch, router to router).

| From | Port | To | Port | Cable |
|---|---|---|---|---|
| ISP | G0/0 | Main-Border | G0/1 | Cross-Over |
| Main-Border | G0/0 | Main-Core | Fa0/1 | Straight-Through |
| Main-Core | Fa0/2 | Main-West-Dist | Fa0/1 | Cross-Over |
| Main-Core | Fa0/3 | Main-Central-Dist | Fa0/1 | Cross-Over |
| Main-Core | Fa0/4 | Main-East-Dist | Fa0/1 | Cross-Over |
| Main-West-Dist | Fa0/2 | Main-West-Edge | Fa0/1 | Cross-Over |
| Main-Central-Dist | Fa0/2 | Main-Central-Edge | Fa0/1 | Cross-Over |
| Main-Central-Dist | Fa0/3 | Main-DC-Edge | Fa0/1 | Cross-Over |
| Main-East-Dist | Fa0/2 | Main-East-Edge | Fa0/1 | Cross-Over |
| Main-West-Edge | Fa0/2 | Clinic West PC | Fa0 | Straight-Through |
| Main-West-Edge | Fa0/17 | Counseling West PC | Fa0 | Straight-Through |
| Main-East-Edge | Fa0/17 | Psych East PC | Fa0 | Straight-Through |
| Main-Central-Edge | Fa0/2 | Clinic Central PC | Fa0 | Straight-Through |
| Main-DC-Edge | Fa0/2 | Production DC PC | Fa0 | Straight-Through |

### Edge Switch Port Layout

I used the same port layout on every user edge switch so it's easy to remember:

| Ports | VLAN |
|---|---|
| Fa0/1 | Trunk to the distribution switch |
| Fa0/2 - 6 | Clinic (10) |
| Fa0/7 - 11 | Guest (20) |
| Fa0/12 - 16 | BldgControl (30) |
| Fa0/17 - 21 | Local VLAN (Psych 40 in East, Counseling 50 in West) |

The Data Center edge switch is laid out differently: Fa0/2 - 6 is Production (60), Fa0/7 - 11 is Development (70), and Fa0/12 - 16 is HealthRecords (80).

---

## Step 1: Core Switch

The core switch sits in the middle of the campus. It carries the shared VLANs and the Backbone between the three buildings and connects the border router to the Backbone.

**Notes:**

- `no ip domain-lookup` stops the switch from trying to look up a typo as a hostname. Without it, a mistyped command freezes the CLI for a few seconds while it tries DNS.
- `vtp mode transparent` turns off VTP syncing for this switch. VTP can add or delete VLANs on other switches automatically, so I set every switch to transparent. That way each one only has the VLANs I create on it.
- `vlan <id>` creates a VLAN, and `name <name>` gives it a label.
- `switchport mode access` and `switchport access vlan <id>` make a port belong to one VLAN only. Fa0/1 goes to the border router, so it's put in the Backbone VLAN.
- `interface range` lets me configure several ports at once.
- `switchport mode trunk` turns a port into a trunk so it can carry more than one VLAN.
- `switchport trunk allowed vlan` limits which VLANs can cross the trunk.
- `copy run start` saves the running config to startup so it survives a reload.

```
enable
configure terminal
hostname Main-Core
no ip domain-lookup
vtp mode transparent
vlan 10
 name Clinic
vlan 20
 name Guest
vlan 30
 name BldgControl
vlan 100
 name Backbone
exit
interface fa0/1
 description To Main-Border G0/0
 switchport mode access
 switchport access vlan 100
interface range fa0/2 - 4
 description Trunks to West/Central/East Dist
 switchport mode trunk
 switchport trunk allowed vlan 10,20,30,100
end
copy run start
```

---

## Step 2: Distribution Switches

Each building has a 3560 multilayer switch. These do the actual routing. On a multilayer switch the IP addresses go on the VLAN interfaces (SVIs), not on the physical ports.

**Notes:**

- `ip routing` turns on layer 3 routing. A 3560 won't route between VLANs without it.
- `switchport trunk encapsulation dot1q` has to come before `switchport mode trunk` on a 3560. The 3560 supports more than one trunk type, so it won't make a trunk until you pick one. The 2960 only supports dot1q, so it doesn't have this command.
- `interface vlan <id>` creates an SVI, which is the gateway address for that VLAN. `no shutdown` brings it up.
- `ip ospf message-digest-key 1 md5 HospOSPF` sets the OSPF password on the Backbone interface. Every router on the Backbone has to use the same key, or they won't become neighbors.
- `router ospf 1` starts OSPF. The `1` is a process ID that only matters on this device.
- `router-id` gives each router a fixed OSPF ID. This makes `show ip ospf neighbor` easier to read.
- `area 0 authentication message-digest` turns on MD5 authentication for the whole area.
- `network <address> <wildcard> area 0` tells OSPF which networks to advertise. The wildcard is the opposite of the subnet mask, so `255.255.252.0` becomes `0.0.3.255`.
- `passive-interface vlan <id>` keeps OSPF from sending hellos out user VLANs. The network still gets advertised, but nobody on a user VLAN can try to form an OSPF neighborship. The only interface that actually talks OSPF is VLAN 100.

### Main-Central-Dist

Central is the gateway for the shared VLANs and the Data Center VLANs, so it has the most SVIs. Fa0/1 trunks up to the core, Fa0/2 trunks down to the Central user edge switch, and Fa0/3 trunks down to the Data Center edge switch.

```
enable
configure terminal
hostname Main-Central-Dist
no ip domain-lookup
ip routing
vtp mode transparent
vlan 10
 name Clinic
vlan 20
 name Guest
vlan 30
 name BldgControl
vlan 60
 name Production
vlan 70
 name Development
vlan 80
 name HealthRecords
vlan 100
 name Backbone
exit
interface fa0/1
 description Uplink to Main-Core
 switchport trunk encapsulation dot1q
 switchport mode trunk
interface fa0/2
 description To Main-Central-Edge
 switchport trunk encapsulation dot1q
 switchport mode trunk
interface fa0/3
 description To Main-DC-Edge
 switchport trunk encapsulation dot1q
 switchport mode trunk
interface vlan 10
 ip address 172.16.0.1 255.255.252.0
 no shutdown
interface vlan 20
 ip address 172.16.4.1 255.255.252.0
 no shutdown
interface vlan 30
 ip address 172.16.8.1 255.255.254.0
 no shutdown
interface vlan 60
 ip address 172.16.13.1 255.255.255.0
 no shutdown
interface vlan 70
 ip address 172.16.14.1 255.255.255.0
 no shutdown
interface vlan 80
 ip address 172.16.15.1 255.255.255.0
 no shutdown
interface vlan 100
 ip address 172.16.10.2 255.255.255.0
 ip ospf message-digest-key 1 md5 HospOSPF
 no shutdown
exit
router ospf 1
 router-id 2.2.2.2
 area 0 authentication message-digest
 network 172.16.0.0 0.0.3.255 area 0
 network 172.16.4.0 0.0.3.255 area 0
 network 172.16.8.0 0.0.1.255 area 0
 network 172.16.10.0 0.0.0.255 area 0
 network 172.16.13.0 0.0.0.255 area 0
 network 172.16.14.0 0.0.0.255 area 0
 network 172.16.15.0 0.0.0.255 area 0
 passive-interface vlan 10
 passive-interface vlan 20
 passive-interface vlan 30
 passive-interface vlan 60
 passive-interface vlan 70
 passive-interface vlan 80
end
copy run start
```

### Main-West-Dist

West still needs VLANs 10, 20, and 30 created so it can pass them through to the core, but it doesn't get SVIs for them since Central is their gateway. West only routes Counseling (50) and the Backbone.

```
enable
configure terminal
hostname Main-West-Dist
no ip domain-lookup
ip routing
vtp mode transparent
vlan 10
 name Clinic
vlan 20
 name Guest
vlan 30
 name BldgControl
vlan 50
 name Counseling
vlan 100
 name Backbone
exit
interface range fa0/1 - 2
 description Uplink to Core / Downlink to West-Edge
 switchport trunk encapsulation dot1q
 switchport mode trunk
interface vlan 50
 ip address 172.16.12.1 255.255.255.0
 no shutdown
interface vlan 100
 ip address 172.16.10.3 255.255.255.0
 ip ospf message-digest-key 1 md5 HospOSPF
 no shutdown
exit
router ospf 1
 router-id 3.3.3.3
 area 0 authentication message-digest
 network 172.16.10.0 0.0.0.255 area 0
 network 172.16.12.0 0.0.0.255 area 0
 passive-interface vlan 50
end
copy run start
```

### Main-East-Dist

Same idea as West, but the local VLAN is Psych (40).

```
enable
configure terminal
hostname Main-East-Dist
no ip domain-lookup
ip routing
vtp mode transparent
vlan 10
 name Clinic
vlan 20
 name Guest
vlan 30
 name BldgControl
vlan 40
 name Psych
vlan 100
 name Backbone
exit
interface range fa0/1 - 2
 description Uplink to Core / Downlink to East-Edge
 switchport trunk encapsulation dot1q
 switchport mode trunk
interface vlan 40
 ip address 172.16.11.1 255.255.255.0
 no shutdown
interface vlan 100
 ip address 172.16.10.4 255.255.255.0
 ip ospf message-digest-key 1 md5 HospOSPF
 no shutdown
exit
router ospf 1
 router-id 4.4.4.4
 area 0 authentication message-digest
 network 172.16.10.0 0.0.0.255 area 0
 network 172.16.11.0 0.0.0.255 area 0
 passive-interface vlan 40
end
copy run start
```

---

## Step 3: Edge Switches

The edge switches are where the PCs plug in. Each one has a trunk back to its distribution switch on Fa0/1, and the rest of the ports are access ports split up by VLAN.

**Notes:**

- `spanning-tree portfast` lets an access port start forwarding right away instead of waiting about 30 seconds for spanning tree. It should only go on ports that connect to end devices, never on links to other switches.
- A port assigned to a VLAN that doesn't exist on the switch goes inactive and won't pass traffic. I ran into this on the East edge switch when I copied the West config and forgot to change VLAN 50 to 40. Psych East couldn't ping anything until I created VLAN 40 and moved Fa0/17 - 21 into it.

### Main-West-Edge

```
enable
configure terminal
hostname Main-West-Edge
no ip domain-lookup
vtp mode transparent
vlan 10
 name Clinic
vlan 20
 name Guest
vlan 30
 name BldgControl
vlan 50
 name Counseling
exit
interface fa0/1
 description Trunk to Main-West-Dist
 switchport mode trunk
interface range fa0/2 - 6
 switchport mode access
 switchport access vlan 10
 spanning-tree portfast
interface range fa0/7 - 11
 switchport mode access
 switchport access vlan 20
 spanning-tree portfast
interface range fa0/12 - 16
 switchport mode access
 switchport access vlan 30
 spanning-tree portfast
interface range fa0/17 - 21
 switchport mode access
 switchport access vlan 50
 spanning-tree portfast
end
copy run start
```

### Main-East-Edge

```
enable
configure terminal
hostname Main-East-Edge
no ip domain-lookup
vtp mode transparent
vlan 10
 name Clinic
vlan 20
 name Guest
vlan 30
 name BldgControl
vlan 40
 name Psych
exit
interface fa0/1
 description Trunk to Main-East-Dist
 switchport mode trunk
interface range fa0/2 - 6
 switchport mode access
 switchport access vlan 10
 spanning-tree portfast
interface range fa0/7 - 11
 switchport mode access
 switchport access vlan 20
 spanning-tree portfast
interface range fa0/12 - 16
 switchport mode access
 switchport access vlan 30
 spanning-tree portfast
interface range fa0/17 - 21
 switchport mode access
 switchport access vlan 40
 spanning-tree portfast
end
copy run start
```

### Main-Central-Edge

The Central user switch only needs the three shared VLANs.

```
enable
configure terminal
hostname Main-Central-Edge
no ip domain-lookup
vtp mode transparent
vlan 10
 name Clinic
vlan 20
 name Guest
vlan 30
 name BldgControl
exit
interface fa0/1
 description Trunk to Main-Central-Dist
 switchport mode trunk
interface range fa0/2 - 6
 switchport mode access
 switchport access vlan 10
 spanning-tree portfast
interface range fa0/7 - 11
 switchport mode access
 switchport access vlan 20
 spanning-tree portfast
interface range fa0/12 - 16
 switchport mode access
 switchport access vlan 30
 spanning-tree portfast
end
copy run start
```

### Main-DC-Edge

The Data Center switch only carries the three server VLANs.

```
enable
configure terminal
hostname Main-DC-Edge
no ip domain-lookup
vtp mode transparent
vlan 60
 name Production
vlan 70
 name Development
vlan 80
 name HealthRecords
exit
interface fa0/1
 description Trunk to Main-Central-Dist
 switchport mode trunk
interface range fa0/2 - 6
 switchport mode access
 switchport access vlan 60
 spanning-tree portfast
interface range fa0/7 - 11
 switchport mode access
 switchport access vlan 70
 spanning-tree portfast
interface range fa0/12 - 16
 switchport mode access
 switchport access vlan 80
 spanning-tree portfast
end
copy run start
```

---

## Step 4: Main Border Router

The border router connects the campus to the ISP. G0/0 faces the core switch on the Backbone VLAN, and G0/1 faces the ISP on the public network. It joins OSPF so it can learn the internal routes and hand out a default route to the rest of the campus.

**Notes:**

- `ip route 0.0.0.0 0.0.0.0 152.16.10.2` is a default route. Any traffic that doesn't match a more specific route gets sent to the ISP.
- `default-information originate` tells OSPF to share that default route with the distribution switches. That way they know to send internet traffic to the border router without me adding static routes on each of them.
- I used a /24 on the ISP link instead of a /30 because Part 2 uses the full `152.16.10.0/24` for static NAT. The public IP for the server needs to be on the same subnet as the link.

```
enable
configure terminal
hostname Main-Border
no ip domain-lookup
interface g0/0
 description To Main-Core Fa0/1 (Backbone VLAN 100)
 ip address 172.16.10.1 255.255.255.0
 ip ospf message-digest-key 1 md5 HospOSPF
 no shutdown
interface g0/1
 description To ISP
 ip address 152.16.10.1 255.255.255.0
 no shutdown
exit
ip route 0.0.0.0 0.0.0.0 152.16.10.2
router ospf 1
 router-id 1.1.1.1
 area 0 authentication message-digest
 network 172.16.10.0 0.0.0.255 area 0
 default-information originate
end
copy run start
```

---

## Step 5: ISP Router

The ISP router stands in for the internet. In Part 1 it only connects to Main. North and South get connected in Part 2.

**Notes:**

- `interface loopback0` creates a virtual interface that's always up. I gave it `8.8.8.8` so there's an "internet" address to test against later.

```
enable
configure terminal
hostname ISP
no ip domain-lookup
interface g0/0
 description To Main-Border
 ip address 152.16.10.2 255.255.255.0
 no shutdown
interface loopback0
 description Simulated Internet host
 ip address 8.8.8.8 255.255.255.255
end
copy run start
```

---

## Step 6: Workstations

On each PC I went to **Desktop -> IP Configuration** and entered a static IP, mask, and gateway from that PC's VLAN.

| PC | VLAN | IP Address | Subnet Mask | Default Gateway |
|---|---|---|---|---|
| Clinic West | 10 | 172.16.0.10 | 255.255.252.0 | 172.16.0.1 |
| Clinic Central | 10 | 172.16.0.11 | 255.255.252.0 | 172.16.0.1 |
| Psych East | 40 | 172.16.11.10 | 255.255.255.0 | 172.16.11.1 |
| Counseling West | 50 | 172.16.12.10 | 255.255.255.0 | 172.16.12.1 |
| Production DC | 60 | 172.16.13.10 | 255.255.255.0 | 172.16.13.1 |

Clinic West and Clinic Central are in different buildings but on the same VLAN, so they share the same subnet and gateway.

---

## Verification Commands

| Command | What it shows |
|---|---|
| `show vlan brief` | Every VLAN on the switch and which ports are in it |
| `show interfaces trunk` | Which ports are trunking and which VLANs are allowed and active on them |
| `show ip interface brief` | Each interface or SVI, its IP, and whether it's up/up |
| `show ip ospf neighbor` | The OSPF neighbors this router has found |
| `show ip ospf` | OSPF details, including whether MD5 authentication is on |
| `show ip route` | The routing table. `O` means learned through OSPF, `C` means directly connected, and `O*E2` is the default route from the border router. |

On the Backbone VLAN, some neighbors show as **2WAY/DROTHER** instead of FULL. That's normal on a shared network like a VLAN. Routers only go FULL with the DR and BDR.

## Part 1 Deliverables

### 1. OSPF Neighbors on Main-Central-Dist

Central should list all three other routers (1.1.1.1, 3.3.3.3, and 4.4.4.4).

<img width="551" height="119" alt="image" src="https://github.com/user-attachments/assets/0acd3670-416a-4787-b1a0-cef599d962db" />

### 2. OSPF Authentication

<img width="447" height="369" alt="image" src="https://github.com/user-attachments/assets/0d156c6c-74f4-4f03-96ec-88bc8934c2e0" />

### 3. Routing Tables on the Distribution Switches

East and West should see the Data Center networks and each other's local VLANs as `O` routes, plus the `O*E2` default route.

<img width="593" height="358" alt="image" src="https://github.com/user-attachments/assets/1d5d5a41-b4fd-4a49-9069-24f2ccafdf27" />

<img width="585" height="344" alt="image" src="https://github.com/user-attachments/assets/2191cfa2-09a9-4233-8e40-005a3e53a573" />

<img width="595" height="344" alt="image" src="https://github.com/user-attachments/assets/629ed546-6dd7-4ad5-ac04-19a4cf474bd6" />

### 4. Pings Between VLANs

| From | To | Path |
|---|---|---|
| Psych East | Counseling West (172.16.12.10) | East to West over the Backbone |
| Psych East | Production DC (172.16.13.10) | East to the Data Center |
| Clinic West | Clinic Central (172.16.0.11) | Same VLAN, layer 2 across the trunks |
| Clinic West | Counseling West (172.16.12.10) | Up to the Central gateway, then over the Backbone to West |

The first ping can drop a packet or two while ARP resolves. That's normal.

<img width="434" height="549" alt="image" src="https://github.com/user-attachments/assets/7b4cead5-2105-48e1-941d-de20dc8d457b" />

<img width="444" height="547" alt="image" src="https://github.com/user-attachments/assets/85b8b31e-cfa0-4d13-83c0-34da57091596" />

---


# Part 2

Part 2 connects North and South to the ISP and adds the services the hospital needs to actually use the network: DHCP at every site, routing through the ISP, static NAT so a Main Campus web server can be reached from the internet, and PAT so every workstation can get out.

## Part 2 Addressing

### Public Links to the ISP

Each border device got the .1 address on its public network, and the ISP got .2 on all three.

| Link | Border Side | ISP Side |
|---|---|---|
| Main | Main-Border G0/1: 152.16.10.1 /24 | ISP G0/0: 152.16.10.2 /24 |
| South | South-Border-Dist VLAN 1: 212.232.16.1 /24 | ISP G0/1: 212.232.16.2 /24 |
| North | North-Border-Dist VLAN 1: 89.25.202.1 /24 | ISP G0/2: 89.25.202.2 /24 |

### New Servers

| Server | VLAN | IP Address | Subnet Mask | Default Gateway | Purpose |
|---|---|---|---|---|---|
| Main-DHCP | 60 Production | 172.16.13.5 | 255.255.255.0 | 172.16.13.1 | DHCP for all Main Campus VLANs |
| Main-Web | 60 Production | 172.16.13.6 | 255.255.255.0 | 172.16.13.1 | Web server, static NAT to 152.16.10.10 |
| North-DHCP | 210 Clinic | 172.16.19.5 | 255.255.255.0 | 172.16.19.1 | DHCP for North |
| South-DHCP | 110 Clinic | 172.16.16.5 | 255.255.255.0 | 172.16.16.1 | DHCP for South |

### New Workstations

Each remote site got one PC on Clinic and one on Guest. The assignment asks for a pool on each of those VLANs, so I needed a PC on each to prove both pools work. Building Control doesn't have a pool, so it didn't get a PC.

| PC | Edge Switch Port | VLAN |
|---|---|---|
| North Clinic | North-Edge Fa0/3 | 210 Clinic |
| North Guest | North-Edge Fa0/7 | 220 Guest |
| South Clinic | South-Edge Fa0/3 | 110 Clinic |
| South Guest | South-Edge Fa0/7 | 120 Guest |

## Part 2 Cabling

| From | Port | To | Port | Cable |
|---|---|---|---|---|
| ISP | G0/1 | South-Border-Dist | G0/1 | Straight-Through |
| ISP | G0/2 | North-Border-Dist | G0/1 | Straight-Through |
| South-Border-Dist | Fa0/1 | South-Edge | Fa0/1 | Cross-Over |
| North-Border-Dist | Fa0/1 | North-Edge | Fa0/1 | Cross-Over |
| Main-DC-Edge | Fa0/3 | Main-DHCP | Fa0 | Straight-Through |
| Main-DC-Edge | Fa0/4 | Main-Web | Fa0 | Straight-Through |
| North-Edge | Fa0/2 | North-DHCP | Fa0 | Straight-Through |
| North-Edge | Fa0/3 | North Clinic PC | Fa0 | Straight-Through |
| North-Edge | Fa0/7 | North Guest PC | Fa0 | Straight-Through |
| South-Edge | Fa0/2 | South-DHCP | Fa0 | Straight-Through |
| South-Edge | Fa0/3 | South Clinic PC | Fa0 | Straight-Through |
| South-Edge | Fa0/7 | South Guest PC | Fa0 | Straight-Through |

The North and South edge switches use the same port layout as the Main Campus: Fa0/2 - 6 Clinic, Fa0/7 - 11 Guest, and Fa0/12 - 16 BldgControl. Main-DC-Edge Fa0/3 and Fa0/4 were already Production ports from Part 1, so the two new Main servers didn't need any switch changes.

---

## Step 7: ISP Links to North and South

The ISP gets two new interfaces, one for each remote site. It doesn't need any routes for normal traffic because all three public networks are directly connected to it. (It does end up needing one host route for the static NAT address, covered in Step 13.) It also never learns about any 172.16.x.x networks, which is the whole reason NAT is needed later.

```
enable
configure terminal
interface g0/1
 description To South-Border-Dist
 ip address 212.232.16.2 255.255.255.0
 no shutdown
interface g0/2
 description To North-Border-Dist
 ip address 89.25.202.2 255.255.255.0
 no shutdown
end
copy run start
```

---

## Step 8: North and South Border/Distribution Switches

At each remote site one 3560 does everything: it routes between the local VLANs and acts as the border router to the ISP.

**Notes:**

- A 3560 port can't hold an IP address directly. The port facing the ISP is left as an access port in **VLAN 1**, and the public IP goes on `interface vlan 1` instead. The VLAN 1 SVI is shut down by default, so it needs `no shutdown`.
- `switchport trunk allowed vlan 210,220,230` keeps VLAN 1 off the trunk to the edge switch. Without it, the public VLAN would be carried into the building.
- The default route points at the ISP's address on the shared network, same as Main-Border.

### North-Border-Dist

```
enable
configure terminal
hostname North-Border-Dist
no ip domain-lookup
ip routing
vtp mode transparent
vlan 210
 name Clinic
vlan 220
 name Guest
vlan 230
 name BldgControl
exit
interface fa0/1
 description Trunk to North-Edge
 switchport trunk encapsulation dot1q
 switchport mode trunk
 switchport trunk allowed vlan 210,220,230
interface g0/1
 description To ISP G0/2
 switchport mode access
 switchport access vlan 1
interface vlan 1
 description Public link to ISP
 ip address 89.25.202.1 255.255.255.0
 no shutdown
interface vlan 210
 ip address 172.16.19.1 255.255.255.0
 no shutdown
interface vlan 220
 ip address 172.16.20.1 255.255.255.0
 no shutdown
interface vlan 230
 ip address 172.16.21.1 255.255.255.0
 no shutdown
exit
ip route 0.0.0.0 0.0.0.0 89.25.202.2
end
copy run start
```

### South-Border-Dist

Same as North, using South's VLANs and addresses.

```
enable
configure terminal
hostname South-Border-Dist
no ip domain-lookup
ip routing
vtp mode transparent
vlan 110
 name Clinic
vlan 120
 name Guest
vlan 130
 name BldgControl
exit
interface fa0/1
 description Trunk to South-Edge
 switchport trunk encapsulation dot1q
 switchport mode trunk
 switchport trunk allowed vlan 110,120,130
interface g0/1
 description To ISP G0/1
 switchport mode access
 switchport access vlan 1
interface vlan 1
 description Public link to ISP
 ip address 212.232.16.1 255.255.255.0
 no shutdown
interface vlan 110
 ip address 172.16.16.1 255.255.255.0
 no shutdown
interface vlan 120
 ip address 172.16.17.1 255.255.255.0
 no shutdown
interface vlan 130
 ip address 172.16.18.1 255.255.255.0
 no shutdown
exit
ip route 0.0.0.0 0.0.0.0 212.232.16.2
end
copy run start
```

---

## Step 9: North and South Edge Switches

These are set up the same way as the Main Campus edge switches, just with the remote site's VLAN numbers.

### North-Edge

```
enable
configure terminal
hostname North-Edge
no ip domain-lookup
vtp mode transparent
vlan 210
 name Clinic
vlan 220
 name Guest
vlan 230
 name BldgControl
exit
interface fa0/1
 description Trunk to North-Border-Dist
 switchport mode trunk
interface range fa0/2 - 6
 switchport mode access
 switchport access vlan 210
 spanning-tree portfast
interface range fa0/7 - 11
 switchport mode access
 switchport access vlan 220
 spanning-tree portfast
interface range fa0/12 - 16
 switchport mode access
 switchport access vlan 230
 spanning-tree portfast
end
copy run start
```

### South-Edge

```
enable
configure terminal
hostname South-Edge
no ip domain-lookup
vtp mode transparent
vlan 110
 name Clinic
vlan 120
 name Guest
vlan 130
 name BldgControl
exit
interface fa0/1
 description Trunk to South-Border-Dist
 switchport mode trunk
interface range fa0/2 - 6
 switchport mode access
 switchport access vlan 110
 spanning-tree portfast
interface range fa0/7 - 11
 switchport mode access
 switchport access vlan 120
 spanning-tree portfast
interface range fa0/12 - 16
 switchport mode access
 switchport access vlan 130
 spanning-tree portfast
end
copy run start
```

---

## Step 10: Routing Through the ISP

With the ISP links up and a default route on every border device, the three sites can reach each other's public addresses. I tested from each border device by pinging the ISP on its shared network and then the other two borders.

| From | Ping |
|---|---|
| Main-Border | 152.16.10.2, 212.232.16.1, 89.25.202.1 |
| North-Border-Dist | 89.25.202.2, 152.16.10.1, 212.232.16.1 |
| South-Border-Dist | 212.232.16.2, 152.16.10.1, 89.25.202.1 |

These pings work before NAT because they come from the public interface addresses. The internal PCs can't get out yet since the ISP has no idea where 172.16.x.x is.

**Screenshot: Main-Border pinging North and South public IPs**

<img width="509" height="219" alt="image" src="https://github.com/user-attachments/assets/936d3b8d-0167-4029-aefc-dfcf8ea61e20" />

**Screenshot: North-Border-Dist pinging Main and South public IPs**

<img width="504" height="213" alt="image" src="https://github.com/user-attachments/assets/75cd1060-0ad9-4fb6-9c79-4bacff554ac7" />

**Screenshot: Default route on a remote border**

<img width="574" height="271" alt="image" src="https://github.com/user-attachments/assets/fdbe03ad-1f33-4351-8450-fb67b9a4c394" />

---

## Step 11: DHCP for the Main Campus

### Main-DHCP Server

The DHCP server lives on the Production VLAN in the Data Center and hands out addresses for every Main Campus VLAN.

1. Under **Desktop -> IP Configuration**, I set a static IP of 172.16.13.5, mask 255.255.255.0, and gateway 172.16.13.1. The gateway matters here because the server has to send replies back to VLANs on other subnets.
2. Under **Services -> DHCP**, I turned the service **On**.
3. I selected the default **serverPool**, changed it to the Backbone values, and clicked **Save**.
4. For every other pool I typed in the values and clicked **Add**.

Every pool starts at .20 so it never hands out a gateway, server, or static address. DNS was left at 0.0.0.0 since the web test uses an IP instead of a name.

| Pool Name | Default Gateway | Start IP | Subnet Mask | Max Users |
|---|---|---|---|---|
| serverPool (Backbone) | 172.16.10.1 | 172.16.10.20 | 255.255.255.0 | 230 |
| Clinic | 172.16.0.1 | 172.16.0.20 | 255.255.252.0 | 1000 |
| Guest | 172.16.4.1 | 172.16.4.20 | 255.255.252.0 | 1000 |
| BldgControl | 172.16.8.1 | 172.16.8.20 | 255.255.254.0 | 490 |
| Production | 172.16.13.1 | 172.16.13.20 | 255.255.255.0 | 230 |
| Development | 172.16.14.1 | 172.16.14.20 | 255.255.255.0 | 230 |
| HealthRecords | 172.16.15.1 | 172.16.15.20 | 255.255.255.0 | 230 |
| Psych | 172.16.11.1 | 172.16.11.20 | 255.255.255.0 | 230 |
| Counseling | 172.16.12.1 | 172.16.12.20 | 255.255.255.0 | 230 |

Psych and Counseling aren't Central VLANs, but the Psych East and Counseling West workstations still need to get IPs from the right pool, so they got pools too.

**Screenshot: Main-DHCP pool list**

<img width="937" height="769" alt="image" src="https://github.com/user-attachments/assets/e754684c-35ad-4e9e-aa64-cfeb1c76e5cc" />

### Helper Addresses

**Notes:**

- `ip helper-address <server IP>` goes on a VLAN interface and forwards DHCP requests to the server. A PC asking for an address sends a broadcast, and routers don't forward broadcasts between VLANs. The helper catches the broadcast and sends it straight to the server as a normal unicast packet.
- When the switch forwards the request, it includes the SVI's IP. The DHCP server uses that address to pick which pool to hand out from. That's why each pool's default gateway has to exactly match its SVI.
- The Production VLAN (60) doesn't need a helper because the server is on that VLAN and hears the broadcasts directly.

**Main-Central-Dist**

```
enable
configure terminal
interface vlan 10
 ip helper-address 172.16.13.5
interface vlan 20
 ip helper-address 172.16.13.5
interface vlan 30
 ip helper-address 172.16.13.5
interface vlan 70
 ip helper-address 172.16.13.5
interface vlan 80
 ip helper-address 172.16.13.5
end
copy run start
```

**Main-East-Dist**

```
enable
configure terminal
interface vlan 40
 ip helper-address 172.16.13.5
end
copy run start
```

**Main-West-Dist**

```
enable
configure terminal
interface vlan 50
 ip helper-address 172.16.13.5
end
copy run start
```

### Main Workstations

I switched Clinic West, Clinic Central, Psych East, and Counseling West from static to **DHCP** under **Desktop -> IP Configuration**. Production DC kept its static IP since servers and Data Center stations are normally static anyway.

| PC | Expected Range | Gateway | DHCP Server |
|---|---|---|---|
| Clinic West | 172.16.0.20 and up | 172.16.0.1 | 172.16.13.5 |
| Clinic Central | 172.16.0.20 and up | 172.16.0.1 | 172.16.13.5 |
| Psych East | 172.16.11.20 and up | 172.16.11.1 | 172.16.13.5 |
| Counseling West | 172.16.12.20 and up | 172.16.12.1 | 172.16.13.5 |

**Screenshot: Psych East DHCP address**

<img width="597" height="653" alt="image" src="https://github.com/user-attachments/assets/e64721d2-501d-4e60-8190-28ab827a926a" />

**Screenshot: Clinic West DHCP address**

<img width="609" height="665" alt="image" src="https://github.com/user-attachments/assets/eb284630-bf2d-483f-b48b-6c371b67a70c" />

---

## Step 12: DHCP for North and South

Each remote site has its own DHCP server on its Clinic VLAN. The default serverPool covers Clinic, and a second pool covers Guest.

### North-DHCP

1. Static IP 172.16.19.5, mask 255.255.255.0, gateway 172.16.19.1
2. **Services -> DHCP -> On**
3. Edited **serverPool** to the Clinic values and clicked **Save**
4. Added the **NorthGuest** pool and clicked **Add**

| Pool Name | Default Gateway | Start IP | Subnet Mask | Max Users |
|---|---|---|---|---|
| serverPool (Clinic) | 172.16.19.1 | 172.16.19.20 | 255.255.255.0 | 230 |
| NorthGuest | 172.16.20.1 | 172.16.20.20 | 255.255.255.0 | 230 |

### South-DHCP

Same steps with a static IP of 172.16.16.5 and gateway 172.16.16.1.

| Pool Name | Default Gateway | Start IP | Subnet Mask | Max Users |
|---|---|---|---|---|
| serverPool (Clinic) | 172.16.16.1 | 172.16.16.20 | 255.255.255.0 | 230 |
| SouthGuest | 172.16.17.1 | 172.16.17.20 | 255.255.255.0 | 230 |

### Helper Addresses

Only the Guest VLAN needs a helper at each site since the server already sits on the Clinic VLAN.

**North-Border-Dist**

```
enable
configure terminal
interface vlan 220
 ip helper-address 172.16.19.5
end
copy run start
```

**South-Border-Dist**

```
enable
configure terminal
interface vlan 120
 ip helper-address 172.16.16.5
end
copy run start
```

### Remote Workstations

All four remote PCs were set to **DHCP**. The Guest PCs are the real test here, because they only get an address if the helper is working.

| PC | Expected Range | Gateway | DHCP Server |
|---|---|---|---|
| North Clinic | 172.16.19.20 and up | 172.16.19.1 | 172.16.19.5 |
| North Guest | 172.16.20.20 and up | 172.16.20.1 | 172.16.19.5 |
| South Clinic | 172.16.16.20 and up | 172.16.16.1 | 172.16.16.5 |
| South Guest | 172.16.17.20 and up | 172.16.17.1 | 172.16.16.5 |

**Screenshot: North Guest DHCP address**

<img width="585" height="656" alt="image" src="https://github.com/user-attachments/assets/ff689722-8600-4083-b799-c78617592d70" />

**Screenshot: South Guest DHCP address**

<img width="613" height="660" alt="image" src="https://github.com/user-attachments/assets/88a05d33-b9ac-4733-9c2a-9fb1083a2929" />

---

## Step 13: Static NAT for the Main Campus Web Server

Static NAT is a permanent one-to-one mapping between a public IP and a private IP. It lets people on the outside start a connection to an inside server, which PAT can't do on its own.

### Main-Web Server

Static IP 172.16.13.6, mask 255.255.255.0, gateway 172.16.13.1. HTTP is on by default under **Services -> HTTP**. I edited `index.html` so the page clearly says it's the Main Campus web server.

### Main-Border

**Notes:**

- `ip nat inside` marks an interface as facing the private network, and `ip nat outside` marks one as facing the public network. NAT only translates traffic moving between an inside and an outside interface.
- `ip nat inside source static <private IP> <public IP>` creates the permanent mapping. Anything sent to 152.16.10.10 gets forwarded to 172.16.13.6.
- I picked 152.16.10.10 because it's in the same /24 as Main-Border's G0/1. This is the reason I used a /24 on the ISP link back in Part 1 instead of a /30.
- On real IOS, the ISP would just ARP for 152.16.10.10 and Main-Border would answer for it. Packet Tracer doesn't do that, so my first browser test from North timed out with "Destination host unreachable" coming from the ISP. The fix was a host route on the ISP that sends 152.16.10.10 straight to Main-Border (see below).

```
enable
configure terminal
interface g0/0
 ip nat inside
interface g0/1
 ip nat outside
exit
ip nat inside source static 172.16.13.6 152.16.10.10
end
copy run start
```

### ISP Host Route

`ip route 152.16.10.10 255.255.255.255 152.16.10.1` is a host route. The /32 mask (`255.255.255.255`) means it matches only that one address. It tells the ISP to hand anything for 152.16.10.10 to Main-Border, which then translates it to the web server.

```
enable
configure terminal
ip route 152.16.10.10 255.255.255.255 152.16.10.1
end
copy run start
```

---

## Step 14: PAT for All Three Sites

PAT (Port Address Translation, also called NAT overload) lets every inside host share one public IP. The router keeps track of each connection with a unique port number so it knows where to send the replies.

**Notes:**

- `access-list 1 permit 172.16.0.0 0.0.255.255` picks which inside addresses are allowed to be translated. It uses a wildcard mask, and `0.0.255.255` covers every internal network in one line.
- `ip nat inside source list 1 interface g0/1 overload` translates anything matching ACL 1 to G0/1's public IP. The `overload` keyword is what makes it PAT instead of one-to-one NAT.
- On the 3560s the physical ports can't be NAT inside or outside, so the NAT settings go on the VLAN interfaces instead. The user VLANs are inside and VLAN 1 is outside.
- Packet Tracer's 3560 rejected `ip nat inside source list 1 interface vlan 1 overload` (with or without the space), even though it's valid on real IOS. I worked around it with `ip nat pool <name> <start> <end> netmask <mask>`, which builds a pool holding just the switch's own public IP. Pointing the NAT rule at that pool with `overload` does the exact same thing.

### Main-Border

G0/0 and G0/1 were already set as inside and outside in Step 13, so this only needs the ACL and the PAT rule. Static NAT and PAT run side by side: the web server always uses 152.16.10.10, and everything else shares 152.16.10.1.

```
enable
configure terminal
access-list 1 permit 172.16.0.0 0.0.255.255
ip nat inside source list 1 interface g0/1 overload
end
copy run start
```

### North-Border-Dist

```
enable
configure terminal
interface vlan 210
 ip nat inside
interface vlan 220
 ip nat inside
interface vlan 230
 ip nat inside
interface vlan 1
 ip nat outside
exit
access-list 1 permit 172.16.0.0 0.0.255.255
ip nat pool NORTH-PAT 89.25.202.1 89.25.202.1 netmask 255.255.255.0
ip nat inside source list 1 pool NORTH-PAT overload
end
copy run start
```

### South-Border-Dist

```
enable
configure terminal
interface vlan 110
 ip nat inside
interface vlan 120
 ip nat inside
interface vlan 130
 ip nat inside
interface vlan 1
 ip nat outside
exit
access-list 1 permit 172.16.0.0 0.0.255.255
ip nat pool SOUTH-PAT 212.232.16.1 212.232.16.1 netmask 255.255.255.0
ip nat inside source list 1 pool SOUTH-PAT overload
end
copy run start
```

---

## Part 2 Verification Commands

| Command | What it shows |
|---|---|
| `ipconfig /all` (on a PC) | The IP, mask, gateway, and DHCP server the PC got |
| `show ip route` | The routing table. `S*` is the static default route to the ISP. |
| `show ip nat translations` | Every active NAT and PAT mapping. PAT entries include a port number after the IP. |
| `show ip nat statistics` | Which interfaces are inside and outside, plus how many translations have happened |
| `show access-lists` | The ACL and how many packets have matched it |

## Part 2 Deliverables

### 1. PAT: Workstations Reaching the Internet

The ISP's loopback (8.8.8.8) stands in for an internet host. I pinged it from a PC at each site and then checked the translations on that site's border. PAT entries time out quickly, so I ran `show ip nat translations` right after each ping.

**Screenshot: Psych East pinging 8.8.8.8**

<img width="439" height="375" alt="image" src="https://github.com/user-attachments/assets/2129f53f-06f2-4641-9295-aa9c5c989dec" />

**Screenshot: PAT translations on Main-Border**

<img width="564" height="131" alt="image" src="https://github.com/user-attachments/assets/232c03f8-e6db-4e34-8eec-15c81ffd2307" />

**Screenshot: North Guest pinging 8.8.8.8**

<img width="424" height="377" alt="image" src="https://github.com/user-attachments/assets/0cfa6e20-3663-44c4-b2d0-0a1101d4c53b" />

**Screenshot: PAT translations on North-Border-Dist**

<img width="551" height="126" alt="image" src="https://github.com/user-attachments/assets/611c2ded-2fe3-4466-aa4a-9313b75d4483" />

**Screenshot: South Clinic pinging 8.8.8.8**

<img width="430" height="391" alt="image" src="https://github.com/user-attachments/assets/e8092ab4-2d16-40ac-8e7b-1bba6511fcd8" />

**Screenshot: PAT translations on South-Border-Dist**

<img width="552" height="117" alt="image" src="https://github.com/user-attachments/assets/f7a61337-698c-460a-9729-c50e3fad5450" />

### 2. Static NAT: Remote Site Reaching the Main Campus Web Server

This is the final test for the whole project. A North workstation opens the web page at 152.16.10.10. The traffic gets PAT'd out of North as 89.25.202.1, crosses the ISP, hits Main-Border, gets translated to 172.16.13.6 by static NAT, and is routed through the campus over OSPF to the web server. The reply takes the same path back and gets untranslated at both ends.

**Screenshot: North Clinic browser on the Main web page**

<img width="703" height="341" alt="image" src="https://github.com/user-attachments/assets/ed7e6f01-03ff-4b58-bcc9-bb972b7f460a" />

**Screenshot: South Guest browser on the Main web page**

<img width="704" height="348" alt="image" src="https://github.com/user-attachments/assets/f29ba6bb-e214-46b2-a949-f183f68388d4" />

**Screenshot: Static NAT entry on Main-Border**

<img width="562" height="105" alt="image" src="https://github.com/user-attachments/assets/9c6deb67-b86b-4158-b697-b2224b4908ac" />
