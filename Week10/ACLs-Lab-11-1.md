# Lab 11-1: Cisco Standard and Extended ACLs

## Overview

In this lab I used a Packet Tracer activity to practice standard and extended named access lists (ACLs). R1 is in the middle of the network and connects to the ISP router, R2, R3, and the server LAN (192.168.20.0/24). R2 has the 192.168.10.0/24 and 192.168.11.0/24 networks, and R3 has 192.168.30.0/24.

The goals were:

1. Ping the PCs and servers to make sure everything could reach everything else
2. Block 192.168.11.0/24 from R3's networks with a standard ACL
3. Block 192.168.10.0/24 from reaching the ISP (200.200.200.1) with an extended ACL
4. Skip the VTY step
5. Complete the bonus tasks with an extended ACL on R1

The enable password on every router is `cisco`.

---

## Task 1: Connectivity Test

Before setting up any ACLs I verified connectivity using ping between the PCs and servers.

```
C:\> ping 192.168.30.10
C:\> ping 192.168.20.200
C:\> ping 192.168.20.201
C:\> ping 192.168.20.210
C:\> ping 200.200.200.1
```

With all the ping tests successful I started configuring the ACLs.

---

## Task 2: Standard ACL on R3

**Goal:** Block traffic from the 192.168.11.0/24 network from reaching R3's networks.

Standard ACLs only look at the source address, so best practice is to put them as close to the destination as possible. That's why this one goes inbound on R3's Serial 0/0/0 which is the link coming from R1.

### Create the ACL

```
R3> enable
Password: cisco
R3# configure terminal
R3(config)# ip access-list standard STND-1
R3(config-std-nacl)# deny 192.168.11.0 0.0.0.255
R3(config-std-nacl)# permit any
R3(config-std-nacl)# exit
```

The `permit any` is important as every ACL ends with a hidden "deny all," so without it R3 would drop everything coming in on that link.

### Apply the ACL

```
R3(config)# interface serial 0/0/0
R3(config-if)# ip access-group STND-1 in
R3(config-if)# end
```

### Verify and Save

```
R3# show access-lists
R3# show ip interface serial 0/0/0
R3# copy run start
```

### Test

| From | Command | Result |
|---|---|---|
| PC3 (192.168.11.10) | `ping 192.168.30.10` | Fails, "Destination host unreachable" from R3 |
| PC1 (192.168.10.10) | `ping 192.168.30.10` | Succeeds |

---

## Task 3: Extended ACL on R2

**Goal:** Stop the 192.168.10.0/24 network from reaching the ISP at 200.200.200.1 while still allowing it to reach everything else.

This rule depends on both the source and the destination, so it needs an extended ACL. Extended ACLs go as close to the source as possible, so this one goes outbound on R2's Serial 0/0/0, the link toward R1 and the ISP.

### Create the ACL

```
R2> enable
Password: cisco
R2# configure terminal
R2(config)# ip access-list extended EXTEND-1
R2(config-ext-nacl)# deny ip 192.168.10.0 0.0.0.255 host 200.200.200.1
R2(config-ext-nacl)# permit ip any any
R2(config-ext-nacl)# exit
```

I used `deny ip` so the rule blocks all traffic to the ISP rather than just pings.

### Apply the ACL

```
R2(config)# interface serial 0/0/0
R2(config-if)# ip access-group EXTEND-1 out
R2(config-if)# end
```

### Verify and Save

```
R2# show access-lists
R2# show ip interface serial 0/0/0
R2# copy run start
```

### Test

| From | Command | Result |
|---|---|---|
| PC1 | `ping 200.200.200.1` | Fails |
| PC1 | `ping 192.168.30.10` | Succeeds |

---

## Task 4: VTY Lines

Skipped, per the lab instructions.

---

## Task 5: Bonus Tasks on R1

I completed all three bonus tasks:

1. Deny the ISP network (200.200.200.0/24) all access to the File Server (192.168.20.210), but allow every other device
2. Allow only mail (SMTP, TCP 25) to the Mail Server (192.168.20.200)
3. Allow only web (HTTP, TCP 80) to the Web Server (192.168.20.201)

An interface can only have one ACL per direction, so I put all three rules into one extended ACL. I applied it outbound on R1's interface to the server LAN, because every packet headed for the servers leaves R1 through that interface no matter where it came from.

### Create the ACL

```
R1> enable
Password: cisco
R1# configure terminal
R1(config)# ip access-list extended SERVER-ACL
R1(config-ext-nacl)# deny ip 200.200.200.0 0.0.0.255 host 192.168.20.210
R1(config-ext-nacl)# permit tcp any host 192.168.20.200 eq 25
R1(config-ext-nacl)# deny ip any host 192.168.20.200
R1(config-ext-nacl)# permit tcp any host 192.168.20.201 eq 80
R1(config-ext-nacl)# deny ip any host 192.168.20.201
R1(config-ext-nacl)# permit ip any any
R1(config-ext-nacl)# exit
```

| Command | What it does |
|---|---|
| `deny ip 200.200.200.0 ... host 192.168.20.210` | Blocks the ISP from the File Server |
| `permit tcp any host 192.168.20.200 eq 25` | Allows mail to the Mail Server |
| `deny ip any host 192.168.20.200` | Blocks everything else to the Mail Server |
| `permit tcp any host 192.168.20.201 eq 80` | Allows web to the Web Server |
| `deny ip any host 192.168.20.201` | Blocks everything else to the Web Server |
| `permit ip any any` | Allows all other traffic |

The command order matters as he router reads the list from top to bottom and stops at the first line that matches. This means that each `permit` has to come before the `deny` for the same server.

### Apply the ACL

```
R1(config)# interface fa0/0
R1(config-if)# ip access-group SERVER-ACL out
R1(config-if)# end
```

### Verify and Save

```
R1# show ip interface brief
R1# show access-lists
R1# copy run start
```

### Test

| From | Command | Result |
|---|---|---|
| PC3 | Web Browser → `192.168.20.201` | Page loads |
| PC3 | `ping 192.168.20.201` | Fails |
| PC3 | `telnet 192.168.20.200 25` | `Trying 192.168.20.200 ...Open` |
| PC3 | `ping 192.168.20.200` | Fails |
| PC3 | `ping 192.168.20.210` | Succeeds |
| ISP | `ping 192.168.20.210` | Fails |

To close the telnet session, press `Ctrl` + `]`.

---

## Saving the Configs

After finishing each router, I saved its config with:

```
copy run start
```

---

## Results

### Check Results

Everything I configured passed.

<img width="636" height="636" alt="Check Results" src="https://github.com/user-attachments/assets/27b82aa6-8df6-47f7-8394-a37ee55327bf" />

### R1 Bonus ACLs (`show access-lists`)

<img width="474" height="144" alt="R1 show access-lists" src="https://github.com/user-attachments/assets/b3fc9122-34bf-40bf-ae15-ab00f6f00f23" />
