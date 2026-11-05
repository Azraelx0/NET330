# NET-330: Build a Network Challenge (Part 2 BPG)

## Overview

This lab picks up where Challenge 1 left off. Foster 202 Co. already had a working internal network, with Burlington and Montreal connected over a T1 serial link and OSPF handling routing between them. This time, the goal was to connect Foster 202 to the outside world through two ISPs and use BGP to reach a Partner company and a Customer company.

Each organization in the topology has its own Autonomous System (AS):

| Organization | AS Number |
|---|---|
| Foster 202 Co. | 3033 |
| Vermont-ISP | 1010 |
| Pacific-ISP | 2054 |
| Partner Company | 34908 |
| Customer Company | 5132 |

Inside Foster 202, OSPF keeps doing its job. Between the different ASes, BGP takes over. BTV-Router sits on the border, so it's the device that ties the two routing protocols together.

### Addressing

| Device | Interface | IP Address | Connects to |
|---|---|---|---|
| Vermont-ISP | Fa0/1 | 192.168.2.1 /30 | BTV-Router |
| Vermont-ISP | Fa0/0 | 192.168.1.1 /30 | Pacific-ISP |
| Pacific-ISP | Fa0/0 | 192.168.1.2 /30 | Vermont-ISP |
| Pacific-ISP | Fa0/1 | 192.168.3.1 /30 | Partner Co |
| Pacific-ISP | S0/1/0 | 192.168.4.1 /30 | Customer Co |
| Partner Co | Fa0/0 | 192.168.3.2 /30 | Pacific-ISP |
| Partner Co | Fa0/1 | 10.15.6.1 /24 | Partner Switch |
| Customer Co | S0/1/0 | 192.168.4.2 /30 | Pacific-ISP |
| Customer Co | Fa0/0 | 10.200.24.1 /24 | Customer Switch |
| BTV-Router | Fa0/1 | 192.168.2.2 /30 | Vermont-ISP |
| Partner PC | NIC | 10.15.6.2 /24 | GW 10.15.6.1 |
| Customer PC | NIC | 10.200.24.2 /24 | GW 10.200.24.1 |

Everything from Challenge 1 (the 172.16.x.x networks, VLANs, and OSPF) stayed the same.

---

## Part 1: Configuring Interfaces

### Vermont-ISP

```
enable
configure terminal
hostname Vermont-ISP
interface fa0/1
 ip address 192.168.2.1 255.255.255.252
 no shutdown
 exit
interface fa0/0
 ip address 192.168.1.1 255.255.255.252
 no shutdown
 exit
end
write memory
```

### Pacific-ISP

```
enable
configure terminal
hostname Pacific-ISP
interface fa0/0
 ip address 192.168.1.2 255.255.255.252
 no shutdown
 exit
interface fa0/1
 ip address 192.168.3.1 255.255.255.252
 no shutdown
 exit
interface s0/1/0
 ip address 192.168.4.1 255.255.255.252
 no shutdown
 exit
end
write memory
```

### Partner Co

```
enable
configure terminal
hostname Partner-Co
interface fa0/0
 ip address 192.168.3.2 255.255.255.252
 no shutdown
 exit
interface fa0/1
 ip address 10.15.6.1 255.255.255.0
 no shutdown
 exit
end
write memory
```

### Customer Co

```
enable
configure terminal
hostname Customer-Co
interface s0/1/0
 ip address 192.168.4.2 255.255.255.252
 no shutdown
 exit
interface fa0/0
 ip address 10.200.24.1 255.255.255.0
 no shutdown
 exit
end
write memory
```

### BTV-Router (new interface only)

```
enable
configure terminal
interface fa0/1
 ip address 192.168.2.2 255.255.255.252
 no shutdown
 exit
end
write memory
```

### PCs

- **Partner PC:** 10.15.6.2 / 255.255.255.0, gateway 10.15.6.1
- **Customer PC:** 10.200.24.2 / 255.255.255.0, gateway 10.200.24.1

The Partner and Customer switches are plain layer 2 switches, so like the Montreal switch in Lab 1, they didn't need any config.

### Serial link check

```
show controllers s0/1/0
```

The Pacific-to-Customer link is serial, so one side has to supply the clock. As in Lab 1, Packet Tracer had already set the clock rate on the DCE side, so I didn't need to add one.

---

## Part 2: BGP on the ISPs, Partner, and Customer

BGP setup on each router comes down to three things:

1. `router bgp <AS>`: start BGP using the router's **own** AS number.
2. `neighbor <IP> remote-as <AS>`: list each directly connected peer by its IP and the **peer's** AS number.
3. `network <network> mask <mask>`: advertise the networks that belong to this AS.

One difference from OSPF is that BGP `network` statements use a normal subnet mask, not a wildcard. The mask also has to match a route already in the routing table, or BGP won't advertise it.

The lab guidelines assigned 192.168.1.0/30 and 192.168.2.0/30 to AS 1010, and 192.168.3.0/30 and 192.168.4.0/30 to AS 2054, so each ISP only advertises its own pair.

### Vermont-ISP (AS 1010)

```
router bgp 1010
 neighbor 192.168.2.2 remote-as 3033
 neighbor 192.168.1.2 remote-as 2054
 network 192.168.1.0 mask 255.255.255.252
 network 192.168.2.0 mask 255.255.255.252
 end
write memory
```

Vermont-ISP peers with BTV-Router (Foster 202) and Pacific-ISP.

### Pacific-ISP (AS 2054)

```
router bgp 2054
 neighbor 192.168.1.1 remote-as 1010
 neighbor 192.168.3.2 remote-as 34908
 neighbor 192.168.4.2 remote-as 5132
 network 192.168.3.0 mask 255.255.255.252
 network 192.168.4.0 mask 255.255.255.252
 end
write memory
```

Pacific-ISP is the hub on this side of the network. It peers with Vermont-ISP, Partner Co, and Customer Co.

### Partner Co (AS 34908)

```
router bgp 34908
 neighbor 192.168.3.1 remote-as 2054
 network 10.15.6.0 mask 255.255.255.0
 end
write memory
```

### Customer Co (AS 5132)

```
router bgp 5132
 neighbor 192.168.4.1 remote-as 2054
 network 10.200.24.0 mask 255.255.255.0
 end
write memory
```

### Verifying the sessions

```
show ip bgp summary
```

As each session came up, the console logged `%BGP-5-ADJCHANGE: neighbor ... Up`. `show ip bgp summary` confirmed every neighbor was established and receiving prefixes.

---

## Part 3: Connecting Foster 202 at BTV-Router

BTV-Router is the border between Foster 202's OSPF network and the BGP world outside. It needed three additions.

```
configure terminal
ip route 0.0.0.0 0.0.0.0 192.168.2.1

router ospf 1
 default-information originate
 exit

router bgp 3033
 neighbor 192.168.2.1 remote-as 1010
 redistribute ospf 1
 end
write memory
```

- **`ip route 0.0.0.0 0.0.0.0 192.168.2.1`**: a default route pointing at Vermont-ISP. Any traffic BTV-Router doesn't have a specific route for gets sent there.
- **`default-information originate`**: tells OSPF to pass that default route along to the multilayer switch and MTL-Router. Without this, the internal devices would have no way to send replies back out to the Partner and Customer networks.
- **`router bgp 3033` / `neighbor 192.168.2.1 remote-as 1010`**: starts BGP for Foster 202 and peers with Vermont-ISP.
- **`redistribute ospf 1`**: takes all the networks OSPF knows about inside Foster 202 and advertises them into BGP. This is how the ISPs, Partner, and Customer learn about the 172.16.x.x networks without me listing each one with a `network` statement.

---

## Results

### `sh ip route` on Pacific-ISP

<img width="586" height="425" alt="Pacific-ISP show ip route" src="https://github.com/user-attachments/assets/e57c9053-cad4-4520-9bf0-eeee3664841a" />

### `sh ip route` on Vermont-ISP

<img width="581" height="442" alt="Vermont-ISP show ip route" src="https://github.com/user-attachments/assets/d1c17f34-f757-4461-a823-00cc8cb3eb33" />

### `sh ip route` on BTV-Router

<img width="589" height="447" alt="BTV-Router show ip route" src="https://github.com/user-attachments/assets/d927b604-7e42-429d-90bf-212534d98641" />

### Customer PC pinging DataCenter-Station

<img width="445" height="559" alt="Customer PC pinging DataCenter-Station" src="https://github.com/user-attachments/assets/9b1b3fa6-65fa-4056-9868-ba99a4766474" />
