# NET-330 NAT Lab: PAT and Static NAT

## Goal
Configure host addressing, then set up NAT on the **CC Border Router** so that:

1. Foster and Skiff PCs (private addresses) can reach the Burlington Telecom (BT) server using one shared public IP (**PAT**).
2. The BT server can reach the Ireland Pub Web server through a public address (**Static NAT**).

## Completed PKT File

[Download Lab 6-3 Packet Tracer File](<NET-330 NAT Lab6-3 Starter File.pkt>)

## Subnets

| Network | Purpose |
|---|---|
| 153.104.18.0/24 | BT Server Net |
| 219.93.144.0/24 | CC-BT Net (Champlain public) |
| 192.168.100.0/24 | CC Backbone |
| 192.168.1.0/24 | Skiff |
| 192.168.3.0/24 | Foster |
| 192.168.7.0/24 | Ireland Data Center (IDC) |

## Part 1: Host Addressing

Set on each device under **Desktop → IP Configuration** (Static).

| Device | IP Address | Subnet Mask | Default Gateway |
|---|---|---|---|
| Foster PC1 | 192.168.3.10 | 255.255.255.0 | 192.168.3.1 |
| Foster PC2 | 192.168.3.11 | 255.255.255.0 | 192.168.3.1 |
| Skiff PC1 | 192.168.1.10 | 255.255.255.0 | 192.168.1.1 |
| Skiff PC2 | 192.168.1.11 | 255.255.255.0 | 192.168.1.1 |
| Pub Web SRV | 192.168.7.10 | 255.255.255.0 | 192.168.7.1 |
| Internal SRV | 192.168.7.11 | 255.255.255.0 | 192.168.7.1 |
| BT Server | 153.104.18.10 | 255.255.255.0 | 153.104.18.1 |

The gateway is always the router interface (`.1`) on that subnet. The routers and RIP were already configured in the starter file.

## Part 2: PAT on CC Border

```
enable
configure terminal
```

**1. Define inside and outside interfaces**
```
interface fastethernet 0/0
 ip nat inside
 exit
interface fastethernet 0/1
 ip nat outside
 exit
```
Fa0/0 faces the internal Champlain backbone and Fa0/1 faces Burlington Telecom.

**2. Create the public address pool**
```
ip nat pool CC-PAT 219.93.144.100 219.93.144.100 netmask 255.255.255.0
```
A single unused address from the Champlain public network.

**3. Create the access list**
```
access-list 1 permit 192.168.3.0 0.0.0.255
access-list 1 permit 192.168.1.0 0.0.0.255
```
One line per network allowed to use NAT (Foster and Skiff).

**4. Link the ACL and pool with overload**
```
ip nat inside source list 1 pool CC-PAT overload
```
`overload` makes it PAT, so every host shares 219.93.144.100.

## Part 3: Static NAT for the Pub Web Server

```
ip nat inside source static 192.168.7.10 219.93.144.10
```
Permanently maps the web server's private address to a public one. The inside/outside interfaces from Part 2 already apply.

## Save

```
end
copy running-config startup-config
```

## Verification

**PAT:** From a Foster PC and a Skiff PC, ping the BT server (153.104.18.10). Then on CC Border:
```
show ip nat translations
```
<img width="583" height="262" alt="image" src="https://github.com/user-attachments/assets/7321e341-995f-4d46-ab67-8d78460710ba" />

**Static NAT:** From the BT server, ping 219.93.144.10 and open `http://219.93.144.10` in the web browser.

<img width="709" height="349" alt="image" src="https://github.com/user-attachments/assets/d7d46148-5c3d-4120-b72b-b6da8667f17f" />
