# NET-330 Lab: Configuring OSPF in Packet Tracer

## Overview

In this lab I set up OSPF (Open Shortest Path First) on four Cisco 2911 routers so that two PCs on different networks could talk to each other. OSPF is a dynamic routing protocol which means that instead of typing in every route by hand, the routers share information about the networks they're connected to and build their routing tables automatically.

**Topology:**

- **Border-Router1**, connected to the Data Center router
- **DataCenter-Router3**, the hub connecting all the other routers
- **East-Router2**, connected to the East LAN (East-Switch, East-PC)
- **West-Router4**, connected to the West LAN (West-Switch, West-PC)

<img width="724" height="569" alt="image" src="https://github.com/user-attachments/assets/1f7a79d0-80e9-44fd-a73c-49713b073138" />


**Completed PKT File:** [Lab 8-1 Packet Tracer File](<NET-330-Lab-OSPF-Starter-Caden1.pkt>)

## IP Addressing

All networks use `10.7.x.x` (X = 7).

| Network | Network Address | Mask | Router IPs | Other Devices |
|---|---|---|---|---|
| Border ↔ DataCenter | 10.7.1.0 /29 | 255.255.255.248 | Border: 10.7.1.1, DC: 10.7.1.2 | |
| East ↔ DataCenter | 10.7.1.20 /30 | 255.255.255.252 | East: 10.7.1.21, DC: 10.7.1.22 | |
| DataCenter ↔ West | 10.7.1.32 /30 | 255.255.255.252 | DC: 10.7.1.33, West: 10.7.1.34 | |
| East LAN | 10.7.20.0 /24 | 255.255.255.0 | East: 10.7.20.1 | East-PC: 10.7.20.10 |
| West LAN | 10.7.40.0 /24 | 255.255.255.0 | West: 10.7.40.1 | West-PC: 10.7.40.10 |

The router-to-router links use small /30 subnets because only two devices sit on each link. A /30 gives exactly two usable addresses: the "gateway" router gets the first one and the other router gets the second.

## Step 1: Configure the Routers

For this lab each router gets my name appended to the start of its hostname. Each router was then given its interface IP addresses and set up with OSPF.

**Notes:**

- `router ospf 1` starts OSPF. The `1` is a process ID that only matters on this router.
- `network <address> <wildcard> area 0` tells OSPF which directly connected networks to advertise. It also turns OSPF on for any interface in that range.
- The **wildcard mask** is the opposite of the subnet mask. For example, `255.255.255.252` becomes `0.0.0.3`.
- **Area 0** is the backbone area. All routers in this lab are in it.
- Each router got a `network` line for every network it is directly connected to.
- `write memory` saves the configuration.

### Border-Router1

```
enable
configure terminal
hostname YourName-BorderRouter1
interface g0/0
 ip address 10.7.1.1 255.255.255.248
 no shutdown
exit
router ospf 1
 network 10.7.1.0 0.0.0.7 area 0
end
write memory
```

### DataCenter-Router3

```
enable
configure terminal
hostname YourName-DataCenterRouter3
interface g0/0
 ip address 10.7.1.2 255.255.255.248
 no shutdown
interface g0/1
 ip address 10.7.1.22 255.255.255.252
 no shutdown
interface g0/2
 ip address 10.7.1.33 255.255.255.252
 no shutdown
exit
router ospf 1
 network 10.7.1.0 0.0.0.7 area 0
 network 10.7.1.20 0.0.0.3 area 0
 network 10.7.1.32 0.0.0.3 area 0
end
write memory
```

### East-Router2

```
enable
configure terminal
hostname YourName-EastRouter2
interface g0/0
 ip address 10.7.1.21 255.255.255.252
 no shutdown
interface g0/1
 ip address 10.7.20.1 255.255.255.0
 no shutdown
exit
router ospf 1
 network 10.7.1.20 0.0.0.3 area 0
 network 10.7.20.0 0.0.0.255 area 0
end
write memory
```

### West-Router4

```
enable
configure terminal
hostname YourName-WestRouter4
interface g0/0
 ip address 10.7.1.34 255.255.255.252
 no shutdown
interface g0/1
 ip address 10.7.40.1 255.255.255.0
 no shutdown
exit
router ospf 1
 network 10.7.1.32 0.0.0.3 area 0
 network 10.7.40.0 0.0.0.255 area 0
end
write memory
```

## Step 2: Configure the PCs

On each PC, I went to **Desktop -> IP Configuration** and entered a static IP, subnet mask, and default gateway:

- **East-PC:** 10.7.20.10 / 255.255.255.0, gateway 10.7.20.1
- **West-PC:** 10.7.40.10 / 255.255.255.0, gateway 10.7.40.1

## Verification Commands

| Command | What it shows |
|---|---|
| `show ip interface brief` | Each interface, its IP, and whether it's up |
| `show ip ospf neighbor` | The OSPF neighbors this router has found |
| `show ip route` | The routing table. Routes marked `O` were learned through OSPF, and `C` means directly connected. |
| `ping` | Tests whether one device can reach another |

## Deliverables

### 1. Successful Ping: East-PC to West-PC

<img width="454" height="384" alt="image" src="https://github.com/user-attachments/assets/1daf33c3-7a29-43be-a576-376220921789" />

### 2. `show ip route` on DataCenter-Router3

The East (10.7.20.0) and West (10.7.40.0) networks show up as `O` routes which means they were learned through OSPF.

<img width="590" height="288" alt="image" src="https://github.com/user-attachments/assets/55d8e3f4-1983-4db7-a380-d9144bb61527" />

### 3. `show ip route` on East-Router2

<img width="585" height="268" alt="image" src="https://github.com/user-attachments/assets/7f673305-4993-4c9c-b92f-4df8c687c860" />

### 4. `show ip route` on West-Router4

<img width="592" height="261" alt="image" src="https://github.com/user-attachments/assets/bb2cea94-2925-4424-91b1-3e5711cc02a8" />
