# NET-330: Build a Network Challenge (Part 1)

## Overview

For this lab I built out the network for Foster 202 Co. in Packet Tracer. The company has a main office in Burlington (BTV) and a smaller office in Montreal (MTL), connected by a T1 serial link. The goal was to get every interface configured, set up VLANs on the Burlington multilayer switch, and use OSPF so that all three end networks (BTV Users, BTV Data Center, and MTL) could reach each other without any static routes.

### Topology

**Burlington (BTV)**
- BTV-Router (1841): serial link to Montreal plus a LAN link to the core switch
- BTV-Dist-SW (3550 multilayer switch): handles the VLANs and routes between them
- User-Laptop on VLAN 5 and DataCenter-Station on VLAN 6

**Montreal (MTL)**
- MTL-Router (1841): serial link to Burlington plus a LAN link
- MTL-2950 switch: plain layer 2, no config needed
- Montreal Laptop

### Addressing

| Device | Interface | IP Address | Purpose |
|---|---|---|---|
| BTV-Router | Serial0/1/0 | 172.16.0.1 /30 | WAN link to MTL |
| BTV-Router | Fa0/0 | 172.16.10.1 /24 | Link to core switch (VLAN 10) |
| BTV-Dist-SW | VLAN 10 | 172.16.10.2 /24 | Core link to router |
| BTV-Dist-SW | VLAN 5 | 172.16.5.1 /24 | Users gateway |
| BTV-Dist-SW | VLAN 6 | 172.16.6.1 /24 | Data Center gateway |
| User-Laptop | NIC | 172.16.5.2 /24 | GW 172.16.5.1 |
| DataCenter-Station | NIC | 172.16.6.2 /24 | GW 172.16.6.1 |
| MTL-Router | Serial0/1/0 | 172.16.0.2 /30 | WAN link to BTV |
| MTL-Router | Fa0/0 | 172.16.20.1 /24 | Montreal LAN |
| Montreal Laptop | NIC | 172.16.20.2 /24 | GW 172.16.20.1 |

---

## Part 1: Montreal

I started with Montreal since it's the simpler site. The 2950 switch is just layer 2, so it worked out of the box and I only had to set up the router and the laptop.

### MTL-Router

```
enable
configure terminal
hostname MTL-Router
interface fa0/0
 ip address 172.16.20.1 255.255.255.0
 no shutdown
 exit
interface s0/1/0
 ip address 172.16.0.2 255.255.255.252
 no shutdown
 exit
end
write memory
```
### Montreal Laptop

Under Desktop -> IP Configuration, I set the IP to 172.16.20.2, the mask to 255.255.255.0, and the default gateway to 172.16.20.1. Then I pinged 172.16.20.1 from the laptop to make sure the LAN side was working.

---

## Part 2: BTV-Router and the Serial Link

### BTV-Router

```
enable
configure terminal
hostname BTV-Router
interface fa0/0
 ip address 172.16.10.1 255.255.255.0
 no shutdown
 exit
interface s0/1/0
 ip address 172.16.0.1 255.255.255.252
 no shutdown
 exit
end
write memory
```

This is the same idea as Montreal: the Fa0/0 interface faces the core switch on the 172.16.10.0 network, and the serial interface takes the other usable address on the /30 link.

### Checking the clock rate

```
show controllers s0/1/0
```

On a serial link, one side (the DCE) has to provide the clock. Running this on both routers showed that **MTL-Router was the DCE** and already had a clock rate of 2000000 set by Packet Tracer, while **BTV-Router was the DTE** and was detecting the clock. Because of that, I didn't need to add a `clock rate` command myself. Both sides showed the line protocol coming up.

### Testing the link

```
ping 172.16.0.2
show ip interface brief
```

I pinged across the serial link from BTV-Router to confirm traffic actually passed, and used `show ip interface brief` to check that every interface I configured was up/up.

---

## Part 3: BTV Multilayer Switch and VLANs

The 3550 is the only device in this lab that uses VLANs. The main thing to remember is that on a multilayer switch the IP addresses go on the VLAN interfaces (SVIs), not on the physical ports. The ports just get assigned to a VLAN.

### Creating the VLANs

```
enable
configure terminal
hostname BTV-Dist-SW
vlan 5
 name Users
vlan 6
 name DataCenter
vlan 10
 name Core
 exit
```

### Assigning ports

```
interface fa0/1
 switchport mode access
 switchport access vlan 10
interface fa0/2
 switchport mode access
 switchport access vlan 5
interface fa0/3
 switchport mode access
 switchport access vlan 6
 exit
```

- Note, I swapped the cable from port fa0/6 on the BTV-SW to fa0/3 for better management.

### Creating the SVIs

```
interface vlan 10
 ip address 172.16.10.2 255.255.255.0
 no shutdown
interface vlan 5
 ip address 172.16.5.1 255.255.255.0
 no shutdown
interface vlan 6
 ip address 172.16.6.1 255.255.255.0
 no shutdown
 exit
end
write memory
```

### BTV Laptops

- **User-Laptop:** 172.16.5.2 / 255.255.255.0, gateway 172.16.5.1
- **DataCenter-Station:** 172.16.6.2 / 255.255.255.0, gateway 172.16.6.1

### Verification

```
show vlan brief
show ip interface brief
ping 172.16.10.1
```

---

## Part 4: OSPF Routing

For routing I used OSPF with process ID 1 and everything in area 0. Each device advertises its directly connected networks, and OSPF fills in the rest.

### BTV-Dist-SW

```
configure terminal
ip routing
router ospf 1
 network 172.16.10.0 0.0.0.255 area 0
 network 172.16.5.0 0.0.0.255 area 0
 network 172.16.6.0 0.0.0.255 area 0
end
```

### BTV-Router

```
configure terminal
router ospf 1
 network 172.16.0.0 0.0.0.3 area 0
 network 172.16.10.0 0.0.0.255 area 0
end
```

### MTL-Router

```
configure terminal
router ospf 1
 network 172.16.0.0 0.0.0.3 area 0
 network 172.16.20.0 0.0.0.255 area 0
end
```

### Verification

```
show ip ospf neighbor
show ip route
```

`show ip ospf neighbor` showed BTV-Router with two neighbors (the switch and MTL-Router). `show ip route` showed the remote networks learned through OSPF, marked with an **O**.

---

## Results

### `show ip route` on MTL-Router

<img width="592" height="272" alt="MTL-Router show ip route" src="https://github.com/user-attachments/assets/74bc1c2b-82f7-4ecf-aba5-a4361f6fd9a1" />

MTL-Router has its two directly connected networks (the serial link and the Montreal LAN) and learned the three Burlington networks (172.16.5.0, 172.16.6.0, and 172.16.10.0) through OSPF over the serial link.

### `show ip route` on BTV-Router

<img width="577" height="268" alt="BTV-Router show ip route" src="https://github.com/user-attachments/assets/de172709-4a60-4413-8bdd-f70b48683694" />

BTV-Router has the serial link and the core network as connected routes. It learned the Users and Data Center VLANs from the multilayer switch, and the Montreal network from MTL-Router, all through OSPF.

### User-Laptop pinging Montreal Laptop

<img width="1405" height="357" alt="User-Laptop pinging Montreal Laptop" src="https://github.com/user-attachments/assets/37fc7782-c780-47b3-93d1-9f41554c4e11" />

The ping from User-Laptop (172.16.5.2) to the Montreal Laptop (172.16.20.2) went through, which means the traffic made it from VLAN 5, through the multilayer switch, across BTV-Router and the serial link, and out to Montreal.
