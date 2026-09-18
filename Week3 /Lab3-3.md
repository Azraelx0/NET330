# Setting up DHCP Server
This lab will build upon our previous week's Packet Tracer file. Currently our network is configured as seen below:

<img width="1300" height="627" alt="image" src="https://github.com/user-attachments/assets/16ec5f75-ae24-476e-9a92-9b20883aec78" />

### Network Table (IP Range Give was 10.7.0.0/16):
```
| VLAN | VLAN_NAME    | Hosts Needed | Network         | Netmask          | Router Address  |
|------|--------------|--------------|-----------------|------------------|-----------------|
| 1    | Management   | 250          | 10.7.15.0/24    | 255.255.255.0    | 10.7.15.1       |
| 100  | FacStaff     | 200          | 10.7.14.0/24    | 255.255.255.0    | 10.7.14.1       |
| 110  | Student      | 450          | 10.7.12.0/23    | 255.255.254.0    | 10.7.12.1       |
| 130  | StuLab1      | 35           | 10.7.16.128/26  | 255.255.255.192  | 10.7.16.129     |
| 140  | StuLab2      | 65           | 10.7.16.0/25    | 255.255.255.128  | 10.7.16.1       |
| 200  | StuWireless  | 1024         | 10.7.0.0/21     | 255.255.248.0    | 10.7.0.1        |
| 210  | FSWireless   | 650          | 10.7.8.0/22     | 255.255.252.0    | 10.7.8.1        |
```
## Prep For Lab
Add a server to the network that will become our DHCP server.

1. Just drag and drop a generic server from End Devices in Packet Tracer. Then click on the server and add the following:
- IPv4 Address: 10.7.15.2
- Subnet Mask: 255.255.255.0
- Default Gateway: 10.7.15.1

2. On East-Core-Switch-01 config the following:

Add Fa0/3 as access port on VLAN 1
```
enable
configure terminal

interface FastEthernet 0/3
 switchport mode access
 switchport access vlan 1
exit

end
write memory
```
3. Assign the Mgmt IP to East-Core-Switch-01
```
enable
configure terminal

interface vlan 1
 ip address 10.7.15.1 255.255.255.0
 no shutdown
exit

end
write memory
```
4. Physical Connections

Using copper straight-through connect server's FastEthernet 0/1 to the East-Core-Switch's Fa0/3

5. Test

Ping to both FacStaff-03 and Student-02 shown below:

<img width="438" height="415" alt="image" src="https://github.com/user-attachments/assets/cc1176f1-5f19-4544-bb31-65e02d32daaa" />

### II. Configure the DHCP Server
 
Renamed the generic server from Lab Prep to `DHCP-01`. It's already connected to East-Core-Switch-01 Fa0/3 on VLAN 1 (Management) from last week.
 
Went to the **Services** tab, then **DHCP**, and turned the service **On**.
 
`serverPool` is the default pool and can't be deleted, so I used it for the Management VLAN:
 
```
Default Gateway: 10.7.15.1
DNS Server: 0.0.0.0
Start IP Address: 10.7.15.100
Subnet Mask: 255.255.255.0
```
 
Then added one new pool per user VLAN, using the gateway and mask from the subnet table:
 
```
FacStaff
Default Gateway: 10.7.14.1
Start IP Address: 10.7.14.50
Subnet Mask: 255.255.255.0
Max Users: 200
 
Student
Default Gateway: 10.7.12.1
Start IP Address: 10.7.12.50
Subnet Mask: 255.255.254.0
Max Users: 450
 
Lab1
Default Gateway: 10.7.16.129
Start IP Address: 10.7.16.140
Subnet Mask: 255.255.255.192
Max Users: 35
 
Lab2
Default Gateway: 10.7.16.1
Start IP Address: 10.7.16.20
Subnet Mask: 255.255.255.128
Max Users: 65
```
 
DNS and TFTP were left at `0.0.0.0` for every pool since we're not using either.
 
Started each pool above the static IPs already handed out in Lab 2-1, so DHCP wouldn't hand out an address that's already in use.
 
<img width="" height="" alt="DHCP pools configured on DHCP-01" src="" />
### III. Test the DHCP Server
 
Added a plain workstation directly to East-Core-Switch-01 to test the Management pool before touching the rest of the network.
 
```
enable
configure terminal
 
interface FastEthernet 0/4
switchport mode access
switchport access vlan 1
exit
 
end
wr
```
 
Connected the workstation to Fa0/4 with a copper straight-through cable, then set its IP Configuration to **DHCP**. It picked up `10.7.15.100` with the right gateway and mask, confirming the server itself works.
 
<img width="" height="" alt="Workstation received DHCP address from serverPool" src="" />
### IV. Configure DHCP Relay
 
DHCP requests are broadcasts, and broadcasts don't cross a router. Since East-Core-Switch-01 routes between all the user VLANs, it needs to be told to forward those broadcasts to the DHCP server as a normal unicast packet instead. This is what `ip helper-address` does.
 
#### On East-Core-Switch-01
```
enable
configure terminal
 
interface vlan 100
ip helper-address 10.7.15.2
exit
 
interface vlan 110
ip helper-address 10.7.15.2
exit
 
interface vlan 130
ip helper-address 10.7.15.2
exit
 
interface vlan 140
ip helper-address 10.7.15.2
exit
 
end
wr
```
 
Only needed on East-Core since that's the only switch with the VLAN interfaces (gateways) configured.
 
### V. Configure Clients to use DHCP
 
Went into each FacStaff, Student, and Lab PC/laptop and flipped IP Configuration from **Static** to **DHCP**.
 
Every device picked up an address from the matching pool automatically, based on which VLAN its switch port belongs to.
 
Verification: Ping between devices still worked the same as before, just with DHCP-assigned addresses instead of static ones.
