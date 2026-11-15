# NET-330 IPv6 Lab

## Goal

The goal of this lab was to get an IPv6 host at Champlain College to ping an IPv6 host at Middlebury College. The two colleges connect through the ISP, VTEL. I configured the three routers, used SLAAC on the hosts, and set up RIPng so each side could learn the other's network.

## Addressing

| Network | Prefix |
|---|---|
| Champlain College | `2620:E4:C000::/64` |
| Middlebury College | `2001:1890:139D::/64` |
| VTEL (ISP) | `1800:2200:185::/64` |

On CC-R and MC-R, FastEthernet0/1 faces the college LAN and FastEthernet0/0 faces the VTEL network. On the VTEL router, FastEthernet0/0 connects to the VTEL switch. I saved the config with `copy run start` after every change.

---

## Step I: Configure the Champlain Router (CC-R)

This step gives CC-R an address on the Champlain LAN and turns on IPv6 routing. Cisco routers don't route IPv6 by default, so `ipv6 unicast-routing` is needed. It also makes the router send Router Advertisements, which the host needs for SLAAC.

I created the general prefix `champ-pre`, but I assigned the interface address by typing the full address. This gave me exactly the address I wanted.

```
enable
configure terminal
ipv6 unicast-routing
ipv6 general-prefix champ-pre 2620:E4:C000::/64
interface fastethernet0/1
ipv6 address 2620:E4:C000::1/64
no shutdown
end
copy run start
```

## Step II: Configure the Champlain Host with SLAAC

SLAAC lets the host build its own IPv6 address. It takes the prefix from the router's advertisement and uses its MAC address to fill in the host portion. It also sets the router's link-local address as the default gateway.

On the Champlain Host, I went to Desktop, then IP Configuration, and clicked Auto Config under IPv6. The host picked up an address starting with `2620:E4:C000`. I then tested it from the Command Prompt.

```
ping 2620:e4:c000::1
```

The ping to CC-R succeeded.

## Step III: Configure Middlebury (MC-R and Middlebury Host)

This is the same process as Champlain, just with the Middlebury prefix. My first attempt used the general prefix incorrectly, which caused problems. The details are in the troubleshooting section. The final working config matches the format I used on CC-R.

```
enable
configure terminal
ipv6 unicast-routing
interface fastethernet0/1
no ipv6 address
ipv6 address 2001:1890:139D::1/64
no shutdown
end
copy run start
```

On the Middlebury Host, I clicked Auto Config and got the address `2001:1890:139D:0:202:17FF:FED9:E22B`. I tested it with a ping to the router.

```
ping 2001:1890:139d::1
```

## Step IV: Configure the VTEL Router

The VTEL router needs IPv6 routing turned on so it can advertise its prefix to CC-R and MC-R. The `eui-64` option sets the prefix and then uses the interface MAC address for the host portion. It works like Auto Config but is set on the router itself.

```
enable
configure terminal
ipv6 unicast-routing
interface fastethernet0/0
ipv6 address 1800:2200:185::/64 eui-64
no shutdown
end
copy run start
show ipv6 interface brief
```

VTEL's F0/0 came up with the address `1800:2200:185:0:2D0:FFFF:FE07:BD01`.

## Step V: Configure the ISP-Facing Interfaces on CC-R and MC-R

In this step, the college routers get addresses on the VTEL network. `ipv6 address autoconfig` is the router version of clicking Auto Config on a host. It uses the advertisements coming from VTEL.

I ran this on both routers:

```
configure terminal
interface fastethernet0/0
ipv6 address autoconfig
no shutdown
end
copy run start
show ipv6 interface brief
```

This worked on MC-R, which got `1800:2200:185:0:20A:41FF:FED8:7C01`. It did not work on CC-R. CC-R only got a link-local address, so I configured it with `eui-64` instead. This is covered in the troubleshooting section.

```
configure terminal
interface fastethernet0/0
no ipv6 address autoconfig
ipv6 address 1800:2200:185::/64 eui-64
no shutdown
end
copy run start
```

CC-R's F0/0 then came up with `1800:2200:185:0:201:C7FF:FE71:8E01`. After that, I could ping between all three routers on the VTEL network.

```
ping 1800:2200:185:0:20A:41FF:FED8:7C01
ping 1800:2200:185:0:2D0:FFFF:FE07:BD01
```

## Step VI: Configure RIPng

At this point, each router only knew about its directly connected networks. RIPng shares those routes between the routers. This lets Champlain learn how to reach Middlebury, and Middlebury learn how to reach Champlain, with VTEL in the middle.

On CC-R and MC-R, I enabled RIP on both interfaces:

```
configure terminal
interface fastethernet0/0
ipv6 rip process1 enable
exit
interface fastethernet0/1
ipv6 rip process1 enable
end
copy run start
show ipv6 route
```

On VTEL, only F0/0 needed it:

```
configure terminal
interface fastethernet0/0
ipv6 rip process1 enable
end
copy run start
show ipv6 route
```

After about 30 seconds, the RIP routes (marked **R**) showed up in each routing table.

---

## Results

### VTEL-R routing table

VTEL learned both college networks through RIP. `2001:1890:139D::/64` comes from MC-R, and `2620:E4:C000::/64` comes from CC-R.

<img width="534" height="289" alt="image" src="https://github.com/user-attachments/assets/157cecae-6cc9-447d-b116-70f7de9c3234" />

### CC-R routing table

CC-R learned the Middlebury network `2001:1890:139D::/64` through RIP. The VTEL network shows as **C** (connected) because I assigned that address manually with `eui-64`.

<img width="534" height="313" alt="image" src="https://github.com/user-attachments/assets/74c948af-eced-4870-903d-fe50e21bb589" />

### MC-R routing table

MC-R learned the Champlain network `2620:E4:C000::/64` through RIP. The VTEL network shows as **S** (static) instead of **C**. That's normal for an interface using `autoconfig`. The router learns that network from VTEL's advertisement, so it gets listed as a static route.

<img width="532" height="316" alt="image" src="https://github.com/user-attachments/assets/5a49c7b3-551b-43f3-a70f-205d2311aa2e" />

### Ping from Champlain Host to Middlebury Host

The Champlain Host pinged the Middlebury Host at `2001:1890:139D:0:202:17FF:FED9:E22B`.

<img width="1400" height="707" alt="image" src="https://github.com/user-attachments/assets/773f86fb-2559-42dc-8d48-ed198997c5c3" />

---

## Troubleshooting

### Problem 1: Middlebury Host could not ping MC-R

**What happened:** On MC-R, I tried to use the general prefix with this command:

```
ipv6 address middlebury-pre 2001:1890:139D::/64
```

That command is wrong because I typed the full network address after the prefix name instead of just the host portion of the address, like ::1/64. The router takes the first 64 bits from the general prefix and the rest from what you type. I typed the full network address, and its last 64 bits are all zeros. So the interface got `2001:1890:139D::` instead of `2001:1890:139D::1`, and nothing answered the ping to `::1`.

The right ways to write it would have been either of these:

```
ipv6 address middlebury-pre ::1/64
ipv6 address 2001:1890:139D::1/64
```

**First fix attempt:** I removed the address and added the full address. After that, `show ipv6 interface brief` showed `2001:1890:139D::1` on an up/up interface. The host got a SLAAC address and had MC-R's link-local as its gateway. Pinging the router's link-local address worked, but pinging `2001:1890:139D::1` still timed out. Pinging from the router to the host's global address also failed.

**The real problem:** I ran `show ipv6 route` on MC-R. The only entry was the `FF00::/8` multicast route. There were no **C** or **L** routes for `2001:1890:139D::`. The interface showed the address, but the router never built the connected routes for it. That explains why link-local worked and global addressing didn't.

**Final fix:** I re-ran the config in the same format I used on CC-R. It included `no ipv6 address` and a `shutdown`, `no shutdown` sequence to clear out the interface first and re-entered `ipv6 unicast-routing`.

```
enable
configure terminal
ipv6 unicast-routing
interface fastethernet0/1
no ipv6 address
ipv6 address 2001:1890:139D::1/64
shutdown
no shutdown
end
copy run start
```

After this, the **C** and **L** routes appeared and the host could ping MC-R.

**Lesson:** If an interface shows an address but pings fail, check `show ipv6 route`. The address alone isn't enough. The router also needs the connected and local routes.

### Problem 2: CC-R did not get a VTEL address with autoconfig

**What happened:** After Step V, MC-R and VTEL both had `1800:2200:185:` addresses and could ping each other. CC-R could not ping either of them. `show ipv6 interface brief` on CC-R showed F0/0 as up/up, but it only had a link-local address and no `1800:2200:185:` address.

**What I tried:** I re-applied `ipv6 address autoconfig` and bounced the interface with `shutdown` and `no shutdown`. It still didn't pick up an address. I also tried `show run interface fastethernet0/0` to check the config, but Packet Tracer doesn't support that command. `show running-config` works instead.

**Fix:** I removed autoconfig and used `eui-64`, the same way I configured VTEL. This builds the same kind of address autoconfig would have, using the VTEL prefix plus CC-R's MAC address. The difference is that it doesn't depend on receiving a Router Advertisement.

```
configure terminal
interface fastethernet0/0
no ipv6 address autoconfig
ipv6 address 1800:2200:185::/64 eui-64
no shutdown
end
copy run start
```

CC-R got `1800:2200:185:0:201:C7FF:FE71:8E01` and could ping both MC-R and VTEL.

**Lesson:** Autoconfig on routers can be unreliable in Packet Tracer. If it fails, `eui-64` gives the same result and is more predictable.
