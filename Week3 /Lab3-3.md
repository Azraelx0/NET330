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

##
