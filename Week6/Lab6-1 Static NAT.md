# Lab 6-1: Static NAT

## Goal
Make the internal web server (10.0.0.2) reachable from the outside network (30.0.0.0/8) using the public address **50.0.0.1**. Router 1 (R1) translates between the two addresses.

## Network Diagram

<img width="511" height="266" alt="image" src="https://github.com/user-attachments/assets/d13434b7-c68c-48e0-aa42-5d3738cdf06e" />

## Step 1: Configure Router Interfaces

**R1**
```
enable
configure terminal
hostname R1
interface fastethernet 0/0
 ip address 10.0.0.1 255.0.0.0
 no shutdown
 exit
interface serial 0/0/0
 ip address 20.0.0.2 255.0.0.0
 no shutdown
 exit
```

**R0** (DCE side of the serial link, so it sets the clock rate)
```
enable
configure terminal
hostname R0
interface fastethernet 0/0
 ip address 30.0.0.1 255.0.0.0
 no shutdown
 exit
interface serial 0/0/0
 ip address 20.0.0.1 255.0.0.0
 clock rate 64000
 bandwidth 64
 no shutdown
 exit
```

## Step 2: Configure Static Routing

```
R1(config)# ip route 30.0.0.0 255.0.0.0 20.0.0.1
R0(config)# ip route 50.0.0.0 255.0.0.0 20.0.0.2
```

R0 has a route to the public NAT address (50.0.0.0) but **no route to 10.0.0.0**. The private network stays hidden.

## Step 3: Test Before NAT

From a PC on the 30.0.0.0 network, pinging 30.0.0.1 and 20.0.0.1 should succeed, while pinging 10.0.0.2 should fail because there's no route to it.

## Step 4: Define NAT Inside and Outside Interfaces

```
R1(config)# interface fastethernet 0/0
R1(config-if)# ip nat inside
R1(config-if)# exit
R1(config)# interface serial 0/0/0
R1(config-if)# ip nat outside
R1(config-if)# exit
```

The **inside** interface faces the private network and the **outside** interface faces the public network.

## Step 5: Create the Static NAT Rule

**Syntax**
```
ip nat inside source static <inside-local-IP> <inside-global-IP>
```

**Example**
```
R1(config)# ip nat inside source static 10.0.0.2 50.0.0.1
```

This creates a permanent one-to-one mapping: traffic sent to 50.0.0.1 is forwarded to 10.0.0.2, and traffic from 10.0.0.2 leaves with a source address of 50.0.0.1.

## Step 6: Verify

From a PC, ping 50.0.0.1 (should now succeed), then open a web browser and go to `http://50.0.0.1` to confirm the web page loads.

<img width="438" height="370" alt="image" src="https://github.com/user-attachments/assets/06386573-14ba-48d7-a49f-3f1d996f03d7" />

<img width="719" height="288" alt="image" src="https://github.com/user-attachments/assets/859acbbe-6d97-47a9-8b85-6616283c42e3" />

On R1, these commands confirm the translation:
```
R1# show ip nat translations
R1# show ip nat statistics
```

