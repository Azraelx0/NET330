# Lab 2-1
## Design a network for a school and build in Packet Tracer.

1. Design Addressing

We were given the IP address range of 10.7.0.0/16
```
| VLAN | VLAN_NAME    | Hosts Needed | Network        | Netmask         | Router Address |
|------|--------------|--------------|-----------------|------------------|-----------------|
| 1    | Management   | 250          | 10.7.15.0/24    | 255.255.255.0    | 10.7.15.1       |
| 100  | FacStaff     | 200          | 10.7.14.0/24    | 255.255.255.0    | 10.7.14.1       |
| 110  | Student      | 450          | 10.7.12.0/23    | 255.255.254.0    | 10.7.12.1       |
| 130  | StuLab1      | 35           | 10.7.16.128/26  | 255.255.255.192  | 10.7.16.129     |
| 140  | StuLab2      | 65           | 10.7.16.0/25    | 255.255.255.128  | 10.7.16.1       |
| 200  | StuWireless  | 1024         | 10.7.0.0/21     | 255.255.248.0    | 10.7.0.1        |
| 210  | FSWireless   | 650          | 10.7.8.0/22     | 255.255.252.0    | 10.7.8.1        |
```
2. Start Building Network in Packet Tracer

Here is the base network design 

<img width="1226" height="548" alt="image" src="https://github.com/user-attachments/assets/e551bbfa-3037-411c-94d0-f46a5f32a807" />

  2.1 Edge Configuration

Configure Edge Switches

    Add vlans to the vlan database
        100 and 110 to all
        130 (Lab1) in East-02 switch only
        140 (Lab2) in West-02 switch only

    All edge switches assigned VLAN 100 (FacStaff) on ports 4-12 
    All edge switches assigned VLAN 110 (Student) on ports 13-20
    East-Edge-02 assigned VLAN 130 (Lab1) on ports 21-24
    West-Edge-02 assigned VLAN 140 (Lab2) on ports 21-24

Useful Commands:

(config)interface range FastEthernet 0/x-y (let's you configure multiple ports at one time)
(config-if-range)switchport access vlan x (defines the vlan for all ports in the range)

Configure End User Devices

        Assign FacStaff PC's IP's from VLAN 100 (make sure netmask and gateway are correct)
        Assign Student PC's IP's from VLAN 110
        Assign Lab PC's appropriate IP's

Connect Devices to Edge Switch

        Connect devices with Copper to appropriate ports

Verification that Step 1 is complete:

        Ping devices on same vlan and same switch
        Not able to ping different vlans or different switch
