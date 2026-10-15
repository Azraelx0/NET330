# Lab 6-2: NAT PAT (Port Address Translation)

## Goal
Let every PC on the private 192.168.0.0/24 network reach the outside server (20.0.0.2) using a single shared public address: **30.0.0.120**. Router 1 (R1) is the NAT device.

## Why PAT?
Dynamic NAT translates IP to IP, so it needs one public address for every inside host. PAT (also called **NAT overload**) lets many inside hosts share one public IP by tracking each connection with a unique port number. One public IP can handle roughly 64,000 connections.

## Network Diagram

<img width="540" height="305" alt="image" src="https://github.com/user-attachments/assets/3ea45492-0614-4f40-a3c2-a8a0f6367c11" />


## Step 1: Configure Router Interfaces

**R1**
```
enable
configure terminal
hostname R1
interface fastethernet 0/0
 ip address 192.168.0.1 255.255.255.0
 no shutdown
 exit
interface serial 0/0/0
 ip address 30.0.0.1 255.0.0.0
 no shutdown
 exit
```

**R2**
```
enable
configure terminal
hostname R2
interface fastethernet 0/0
 ip address 20.0.0.1 255.0.0.0
 no shutdown
 exit
interface serial 0/0/0
 ip address 30.0.0.2 255.0.0.0
 no shutdown
 exit
```

## Step 2: Configure Routing

R1 gets a default route (gateway of last resort) pointing at R2:
```
R1(config)# ip route 0.0.0.0 0.0.0.0 30.0.0.2
```

R2 needs no extra route. 30.0.0.120 falls inside its directly connected 30.0.0.0/8 network, so replies go back across the serial link. The 192.168.0.0 network stays hidden.

## Step 3: Test Before NAT

From a PC, ping 20.0.0.2. It should **fail**, since nothing outside knows how to reach 192.168.0.0.

## Step 4: Configure PAT on R1

**1. Define inside and outside interfaces**
```
R1(config)# interface fastethernet 0/0
R1(config-if)# ip nat inside
R1(config-if)# exit
R1(config)# interface serial 0/0/0
R1(config-if)# ip nat outside
R1(config-if)# exit
```
Inside faces the private network; outside faces the public network.

**2. Create the public address pool**
```
R1(config)# ip nat pool test 30.0.0.120 30.0.0.120 netmask 255.0.0.0
```
Syntax: `ip nat pool <name> <start-IP> <end-IP> netmask <mask>`. The start and end are the same because the pool holds only one address.

**3. Create an access list for the inside hosts**
```
R1(config)# access-list 1 permit 192.168.0.0 0.0.0.255
```
This defines which inside addresses are allowed to be translated. Note it uses a **wildcard mask** (0.0.0.255), not a subnet mask.

**4. Tie the ACL and pool together with overload**
```
R1(config)# ip nat inside source list 1 pool test overload
```
Translates any inside source matching ACL 1 to an address from pool `test`. The `overload` keyword is what makes it PAT, letting all hosts share the one IP.

**5. Save the config**
```
R1# copy running-config startup-config
```

## Step 5: Verify

From multiple PCs, ping 20.0.0.2 and open `http://20.0.0.2` in the browser.

<img width="550" height="111" alt="image" src="https://github.com/user-attachments/assets/88ae677f-e1c0-46f5-a414-3c6ca0a9c1e4" />

On R1:
```
R1# show ip nat translations
R1# show ip nat statistics
```
