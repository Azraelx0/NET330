
ping from West-Clinic PC to West-Admin PC

<img width="509" height="233" alt="image" src="https://github.com/user-attachments/assets/2d2e865d-8b1b-458c-8758-12f76fd6541e" />

Ping from West-Clinic PC to East-Admin PC

<img width="1406" height="716" alt="image" src="https://github.com/user-attachments/assets/635d6e42-8d99-4f0e-af6b-2b3510c5c729" />
# Lab 4-1: Small Enterprise Class Lab (NET-330)

## Overview

Built a three-site hospital network (West, Central, East) in Packet Tracer. Each site has a multilayer switch (MLS) at the distribution layer and two edge switches, each with one PC. Each site uses two VLANs (Clinic and Admin), and the three MLSs are linked by a backbone VLAN with OSPF so every site can reach every other site.

**Goal:** West-Clinic PC can ping East-Admin PC.

## Addressing Plan

| VLAN Name | VLAN # | Network | Gateway |
|---|---|---|---|
| West Clinic | 100 | 192.168.10.0/24 | 192.168.10.1 |
| West Admin | 110 | 192.168.11.0/24 | 192.168.11.1 |
| Central Clinic | 200 | 192.168.20.0/24 | 192.168.20.1 |
| Central Admin | 210 | 192.168.21.0/24 | 192.168.21.1 |
| East Clinic | 300 | 192.168.30.0/24 | 192.168.30.1 |
| East Admin | 310 | 192.168.31.0/24 | 192.168.31.1 |
| Backbone | 50 | 192.168.50.0/24 | West .1 / Central .2 / East .3 |

PCs use `.10` in their subnet (e.g. West-Clinic PC = 192.168.10.10).

## Devices and Cabling

- **MLS:** Cisco 3650-24PS (one per site)
- **Edge switches:** Cisco 2960-24TT (North and South wing per site)
- **PCs:** one per edge switch (Clinic on North, Admin on South)

| Link | Cable | Ports |
|---|---|---|
| MLS → North wing switch | Copper Cross-Over | Gi1/0/1 → Fa0/1 |
| MLS → South wing switch | Copper Cross-Over | Gi1/0/2 → Fa0/1 |
| Edge switch → PC | Copper Straight-Through | Fa0/2 → Fa0 |
| West-MLS → Central-MLS | Copper Cross-Over | Gi1/0/3 → Gi1/0/3 |
| Central-MLS → East-MLS | Copper Cross-Over | Gi1/0/4 → Gi1/0/3 |

> **Cable rule:** like devices (switch-to-switch) use crossover; unlike devices (switch-to-PC) use straight-through.

---

## Step 1: Configure the MLS

Example shown for West. Central and East are the same with their own VLANs and IPs.

```
enable
configure terminal
hostname West-MLS
ip routing

vlan 100
 name West-Clinic
vlan 110
 name West-Admin
exit

interface vlan 100
 ip address 192.168.10.1 255.255.255.0
 no shutdown
interface vlan 110
 ip address 192.168.11.1 255.255.255.0
 no shutdown
exit

interface gi1/0/1
 switchport mode trunk
interface gi1/0/2
 switchport mode trunk
end
copy run start
```

- `ip routing` turns on Layer 3 routing so the MLS can route between VLANs.
- `vlan <#>` / `name` creates a VLAN and gives it a name.
- `interface vlan <#>` creates an SVI (switched virtual interface), a virtual interface that acts as the default gateway for that VLAN.
- `switchport mode trunk` makes the port a trunk, which carries multiple VLANs over one link using 802.1Q tags.

> The lab says to run `switchport trunk encapsulation dot1q` before setting trunk mode. On this 3650, the command was rejected because the switch only supports dot1q and uses it automatically.

## Step 2: Configure the Edge Switches

Example shown for North-West. Each edge switch gets both of its site's VLANs, with the PC port in the correct one.

```
enable
configure terminal
hostname NW-Wing-SW
vlan 100
 name West-Clinic
vlan 110
 name West-Admin
exit

interface fa0/1
 switchport mode trunk
exit
interface fa0/2
 switchport mode access
 switchport access vlan 100
end
copy run start
```

- `switchport mode access` makes the port an access port, which carries one VLAN (used for end devices).
- `switchport access vlan <#>` assigns the access port to a VLAN.

| Switch | PC Port VLAN |
|---|---|
| NW-Wing-SW | 100 |
| SW-Wing-SW | 110 |
| NC-Wing-SW | 200 |
| SC-Wing-SW | 210 |
| NE-Wing-SW | 300 |
| SE-Wing-SW | 310 |

## Step 3: Configure the PCs

On each PC, go to **Desktop → IP Configuration** and set a static IP, mask, and gateway.

| PC | IP | Mask | Gateway |
|---|---|---|---|
| West-Clinic | 192.168.10.10 | 255.255.255.0 | 192.168.10.1 |
| West-Admin | 192.168.11.10 | 255.255.255.0 | 192.168.11.1 |
| Central-Clinic | 192.168.20.10 | 255.255.255.0 | 192.168.20.1 |
| Central-Admin | 192.168.21.10 | 255.255.255.0 | 192.168.21.1 |
| East-Clinic | 192.168.30.10 | 255.255.255.0 | 192.168.30.1 |
| East-Admin | 192.168.31.10 | 255.255.255.0 | 192.168.31.1 |

## Step 4: Test Each Site

Before connecting the sites, verify that routing between VLANs works at each site by pinging the Admin PC from the Clinic PC.

```
ping 192.168.11.10
```

Repeat for Central and East. All three succeeded.

## Step 5: Build the Backbone (VLAN 50)

Put the MLS-to-MLS links in VLAN 50 and give each MLS an IP on it. Example for Central (the middle switch, so it has two backbone ports):

```
configure terminal
vlan 50
 name Backbone
exit
interface gi1/0/3
 switchport mode access
 switchport access vlan 50
interface gi1/0/4
 switchport mode access
 switchport access vlan 50
exit
interface vlan 50
 ip address 192.168.50.2 255.255.255.0
 no shutdown
end
copy run start
```

West (`.1`) and East (`.3`) are the same, each with one backbone port (Gi1/0/3).

## Step 6: Configure OSPF

The same commands go on all three MLSs:

```
configure terminal
router ospf 1
 network 192.168.0.0 0.0.255.255 area 0
end
copy run start
```

- `router ospf 1` starts OSPF process 1. OSPF is a routing protocol that lets routers share their networks automatically.
- `network 192.168.0.0 0.0.255.255 area 0` enables OSPF on every interface with a 192.168.x.x address, in backbone area 0. The wildcard mask `0.0.255.255` means the first two octets must match and the last two can be anything.

## Step 7: Verify

```
show ip ospf neighbor
show ip route
```

- On Central-MLS, both West and East appeared as neighbors in the **FULL** state.
- The routing table showed local networks as **C** (connected) and the other sites' networks as **O** (learned through OSPF).

## Final Test

From West-Clinic PC:

```
ping 192.168.31.10
```

The ping succeeded.

<!-- Add screenshot here -->


---

## New Commands

| Command | Purpose |
|---|---|
| `hostname <name>` | Sets the device name |
| `ip routing` | Enables Layer 3 routing on the MLS |
| `vlan <#>` / `name <name>` | Creates and names a VLAN |
| `interface vlan <#>` | Creates an SVI (VLAN gateway) |
| `interface range <ports>` | Configures multiple ports at once |
| `switchport mode trunk` | Makes a port a trunk |
| `switchport trunk encapsulation dot1q` | Sets the trunk tagging method (not needed on this 3650) |
| `switchport mode access` | Makes a port an access port |
| `switchport access vlan <#>` | Assigns an access port to a VLAN |
| `router ospf 1` | Starts OSPF |
| `network <ip> <wildcard> area 0` | Enables OSPF on matching interfaces |
| `copy run start` | Saves the running config |
| `show vlan brief` | Lists VLANs and their access ports |
| `show interfaces trunk` | Shows trunk ports and their VLANs |
| `show ip interface brief` | Shows interface status and IPs |
| `show cdp neighbors` | Shows directly connected Cisco devices and ports |
| `show ip ospf neighbor` | Shows OSPF neighbors |
| `show ip route` | Shows the routing table |
| `do <command>` | Runs a show command from config mode |

## Troubleshooting

| Issue | Cause | Fix |
|---|---|---|
| `interface range` failed on `switchport trunk encapsulation dot1q` | Packet Tracer quirk on the 3650 | Configured ports one at a time |
| `% Invalid input` on `switchport trunk encapsulation dot1q` | This 3650 only supports dot1q, so the command doesn't exist | Skipped it and used `switchport mode trunk` directly; `show interfaces trunk` confirmed 802.1q |
| `SPANTREE-2-RECV_PVID_ERR` and port blocked on edge switch | The uplink was on Fa0/1, not Gi0/1 as expected, and was set as an access port | Used `show cdp neighbors` to find the real uplink port and made it a trunk |
| `% Invalid input` on `switchport mode access vlan 100` | Typo | Correct command is `switchport access vlan 100` |
| `Access VLAN does not exist. Creating vlan 210` | VLAN wasn't created before assigning the port | Not an error; IOS auto-created it. Went back and created and named both VLANs properly |
| Hostname still showed `Switch` | The Packet Tracer display name is not the IOS hostname | Set it with `hostname` |
| `CDP-4-NATIVE_VLAN_MISMATCH` on backbone link | One end of the link was in VLAN 50, the other still in VLAN 1 | Configured the other MLS's port in VLAN 50 |
| Same neighbor listed twice in `show cdp neighbors` | Stale CDP entry left over from the port change | Aged out on its own (`clear cdp table` also works) |
| `Destination host unreachable` from 192.168.10.1 when pinging East | West-MLS had no route to East's subnets | Configured OSPF on all three MLSs |
