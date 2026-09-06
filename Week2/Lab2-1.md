# Lab 2-1
## Design a network for a school and build in Packet Tracer.

### Design Addressing

We were given the IP address range of 10.7.0.0/16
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
### Start Building Network in Packet Tracer

Here is the base network design 

<img width="1226" height="548" alt="image" src="https://github.com/user-attachments/assets/e551bbfa-3037-411c-94d0-f46a5f32a807" />

1. Edge Configuration

Configure Edge Switches

Add vlans to the vlan database:
- 100 and 110 to all
- 130 (Lab1) in East-02 switch only
- 140 (Lab2) in West-02 switch only
- All edge switches assigned VLAN 100 (FacStaff) on ports 4-12 
- All edge switches assigned VLAN 110 (Student) on ports 13-20
- East-Edge-02 assigned VLAN 130 (Lab1) on ports 21-24
- West-Edge-02 assigned VLAN 140 (Lab2) on ports 21-24

First, we select the switch we want to configure. so East-Edge-01

Now enter the CLI by selecting the CLI tab

Press enter, then type the following commands

```enable```

```config terminal``` (configure terminal works as well)

<img width="458" height="62" alt="image" src="https://github.com/user-attachments/assets/027f2e22-3285-4061-a9c3-58fff2a41cdd" />

Now we're ready to configure the switch

To do this in the most efficient way possible we will use the following command templates

Note: the (config) and (config-if-range) show what terminal level you should be in for each command

```(config)interface range FastEthernet 0/x-y (let's you configure multiple ports at one time)```

```(config-if-range)switchport access vlan x (defines the vlan for all ports in the range)```

Create the vlans

```vlan 100```
```name FacStaff```

Can delete vlan with commmand ```no vlan x``` (replace x with vlan number)

Repeat for Student vlan (note I won't repeat the above commands for the rest of the switches but they will be in the screenshots)

<img width="342" height="85" alt="image" src="https://github.com/user-attachments/assets/8828ec21-ebc0-4fe7-9fb7-6b3314267225" />


Now we will add vlan 100 (FacStaff) on ports 4-12 and vlan 110 (Student) on ports 13-20

```(config)interface range FastEthernet 0/4-12```

```(config-if-range)switchport access vlan 100```

Then type ```end``` (this command exits any config level and returns you to privileged terminal) and ```write memory``` (can also do wr or write mem) to save the config

Repeat this for the following switches and vlans

Configure End User Devices:
- Assign FacStaff PC's IP's from VLAN 100
- Assign Student PC's IP's from VLAN 110
- Assign Lab PC's appropriate IP's

FacStaff PCs (VLAN 100 — 10.7.14.0/24, GW 10.7.14.1)
Device	    Switch	      IP Address	Mask	        Gateway
FacStaff-01	East-Edge-01	10.7.14.11	255.255.255.0	10.7.14.1
FacStaff-02	East-Edge-01	10.7.14.12	255.255.255.0	10.7.14.1
FacStaff-03	East-Edge-02	10.7.14.13	255.255.255.0	10.7.14.1
FacStaff-04	East-Edge-02	10.7.14.14	255.255.255.0	10.7.14.1
FacStaff-05	West-Edge-01	10.7.14.15	255.255.255.0	10.7.14.1
FacStaff-06	West-Edge-02	10.7.14.16	255.255.255.0	10.7.14.1

Student Laptops (VLAN 110 — 10.7.12.0/23, GW 10.7.12.1)
Device	    Switch	      IP Address	Mask	        Gateway
Student-01	East-Edge-01	10.7.12.11	255.255.254.0	10.7.12.1
Student-02	East-Edge-01	10.7.12.12	255.255.254.0	10.7.12.1
Student-03	East-Edge-02	10.7.12.13	255.255.254.0	10.7.12.1
Student-04	East-Edge-02	10.7.12.14	255.255.254.0	10.7.12.1
Student-05	West-Edge-01	10.7.12.15	255.255.254.0	10.7.12.1
Student-06	West-Edge-02	10.7.12.16	255.255.254.0	10.7.12.1

Lab PCs (East-Edge-02 = VLAN 130, West-Edge-02 = VLAN 140)
```Device	Switch	      VLAN IP Address	  Mask	          Gateway```
```Lab1-01	East-Edge-02	130	 10.7.16.130	255.255.255.192	10.7.16.129```
```Lab1-02	East-Edge-02	130	 10.7.16.131	255.255.255.192	10.7.16.129```
```Lab2-01	West-Edge-02	140	 10.7.16.10	  255.255.255.128	10.7.16.1```


Connect Devices to Edge Switch
Connect devices with Copper to appropriate ports

Verification that Step 1 was successful:
- Ping devices on same vlan and same switch
- Not able to ping different vlans or different switch


2. Configure Trunking

Configure trunk ports for Core switches

Add vlans 100, 110, 130, and 140 to the vlan database on Core Switches

Configure FastEthernet 0/1 and 0/2 as trunk ports for the appropriate vlans

Configure trunk ports for Edge switches

Configure FastEthernet 0/1 as trunk port for the appropriate vlans

3. Connect Edge Switches to Core

Create Cross-over cable connection between edge switch and core switch trunk ports

Verification: You should now be able to ping between two systems on the same VLAN on different switches

4. Enable Routing

The Core Switches are multi-layer and can route

We will use the EAST-Core Switch as the Router

Enable routing on the the East-Core Switch

Assign the router addresses from the table in step 1 to:

VLANs 100,110,130, 140 to East-Core

Verification: You should now be able to ping between two systems on different VLANs in EAST 

5.  Configure East-West Trunk

Configure Gigabit Ethernet 0/1 on both East and West core switches as trunk ports for defined vlans

Copper "cross-over" connector to connect those trunk ports

Verification: You should be able to ping between all devices!

