# IPsec Site-to-Site VPN Lab

## Overview
This lab builds a site-to-site IPsec VPN in Cisco Packet Tracer between Champlain College and Middlebury College across the VTEL ISP. Traffic between the two private LANs is encrypted inside the tunnel, while the ISP never learns a route to either private network.

**Devices:** 3x Cisco 1841 routers (Champlain, VTEL ISP, Middlebury), 2x switches, 2x servers

---

## Network Addressing

| Device | Interface | IP Address / Mask | Purpose |
|---|---|---|---|
| VTEL ISP | Fa0/0 | 216.93.144.1 /24 | Link to Champlain |
| VTEL ISP | Fa0/1 | 140.230.18.1 /24 | Link to Middlebury |
| Champlain Router | Fa0/0 | 216.93.144.2 /24 | Champlain public IP |
| Champlain Router | Fa0/1 | 172.16.84.1 /24 | Champlain LAN gateway |
| Middlebury Router | Fa0/0 | 140.230.18.2 /24 | Middlebury public IP |
| Middlebury Router | Fa0/1 | 192.168.25.1 /24 | Middlebury LAN gateway |
| Champlain Server | Fa0 | 172.16.84.100 /24 | GW 172.16.84.1 |
| Middlebury Server | Fa0 | 192.168.25.50 /24 | GW 192.168.25.1 |

---

## Part 1: Interface and Routing Configuration

### VTEL ISP Router
Configures both public-facing interfaces. VTEL has no routes to the private networks, which shows that private traffic can only cross through the VPN.

```
enable
configure terminal
hostname VTEL
interface fa0/0
 ip address 216.93.144.1 255.255.255.0
 no shutdown
interface fa0/1
 ip address 140.230.18.1 255.255.255.0
 no shutdown
end
copy run start
```

### Champlain Router
Configures the public and private interfaces and adds a default route pointing to VTEL.

```
enable
configure terminal
hostname champ-router
interface fa0/0
 ip address 216.93.144.2 255.255.255.0
 no shutdown
interface fa0/1
 ip address 172.16.84.1 255.255.255.0
 no shutdown
exit
ip route 0.0.0.0 0.0.0.0 216.93.144.1
end
copy run start
```

### Middlebury Router
Same as Champlain, using Middlebury's addresses.

```
enable
configure terminal
hostname midd-router
interface fa0/0
 ip address 140.230.18.2 255.255.255.0
 no shutdown
interface fa0/1
 ip address 192.168.25.1 255.255.255.0
 no shutdown
exit
ip route 0.0.0.0 0.0.0.0 140.230.18.1
end
copy run start
```

### Servers
Static IPs set under **Desktop > IP Configuration**.

| Server | IP | Subnet Mask | Default Gateway |
|---|---|---|---|
| Champlain Server | 172.16.84.100 | 255.255.255.0 | 172.16.84.1 |
| Middlebury Server | 192.168.25.50 | 255.255.255.0 | 192.168.25.1 |

### Connectivity Check
Confirms the public path works before building the VPN.

```
champ-router# ping 140.230.18.2
```

**Screenshot: Successful public ping (Champlain to Middlebury)**

<img width="549" height="126" alt="image" src="https://github.com/user-attachments/assets/77f3e4c5-f860-4b1f-9f1a-b46b2f74af40" />

---

## Part 2: Champlain Router VPN Configuration

### Step 1: Interesting Traffic ACL
Defines which traffic gets encrypted: Champlain private to Middlebury private.

```
enable
configure terminal
access-list 110 permit ip 172.16.84.0 0.0.0.255 192.168.25.0 0.0.0.255
```

### Step 2: IKE Phase 1 (ISAKMP Policy)
Sets up the secure management tunnel used to negotiate keys: AES-256, pre-shared key auth, DH group 5.

```
crypto isakmp policy 10
 encryption aes 256
 authentication pre-share
 group 5
 exit
crypto isakmp key NET330 address 140.230.18.2
```

### Step 3: IKE Phase 2 (IPsec Policy)
Defines how the actual data is protected (ESP-AES with SHA-HMAC) and binds the peer, transform set, and ACL into a crypto map.

```
crypto ipsec transform-set VPN-SET esp-aes esp-sha-hmac
crypto map VPN-MAP 10 ipsec-isakmp
 description VPN connection to Middlebury
 set peer 140.230.18.2
 set transform-set VPN-SET
 match address 110
 exit
```

### Step 4: Apply Crypto Map to Outgoing Interface
Turns on the VPN on the public interface.

```
interface fa0/0
 crypto map VPN-MAP
end
copy run start
```

---

## Part 3: Middlebury Router VPN Configuration
Mirror image of Champlain: the ACL source and destination are reversed, and the peer and key address point to Champlain's public IP.

```
enable
configure terminal
access-list 110 permit ip 192.168.25.0 0.0.0.255 172.16.84.0 0.0.0.255

crypto isakmp policy 10
 encryption aes 256
 authentication pre-share
 group 5
 exit
crypto isakmp key NET330 address 216.93.144.2

crypto ipsec transform-set VPN-SET esp-aes esp-sha-hmac
crypto map VPN-MAP 10 ipsec-isakmp
 description VPN connection to Champlain
 set peer 216.93.144.2
 set transform-set VPN-SET
 match address 110
 exit

interface fa0/0
 crypto map VPN-MAP
end
copy run start
```

---

## Part 4: Verification
Generate traffic between the servers to bring the tunnel up, then confirm packets are being encrypted and decrypted on both routers.

**From Champlain Server:**
```
ping 192.168.25.50
```

**From Middlebury Server:**
```
ping 172.16.84.100
```

**Screenshot: Server-to-server pings succeeding**

<img width="448" height="456" alt="image" src="https://github.com/user-attachments/assets/3351eafd-7026-4d23-8aec-af943c5827ee" />

<img width="449" height="367" alt="image" src="https://github.com/user-attachments/assets/81c1b807-bb69-4748-94da-c06c68fd40a0" />

**On both routers:**
```
show crypto ipsec sa
```
Look for non-zero `#pkts encaps/encrypt` and `#pkts decaps/decrypt` counters, plus inbound and outbound ESP SAs.

**Screenshot: `show crypto ipsec sa` on Champlain Router**

<img width="541" height="336" alt="image" src="https://github.com/user-attachments/assets/f71d858f-a49e-4f3a-83c2-1d7e107d38d1" />

**Screenshot: `show crypto ipsec sa` on Middlebury Router**

<img width="552" height="338" alt="image" src="https://github.com/user-attachments/assets/8f7b0979-70e5-41e3-8449-a7fcbdddd1d5" />
