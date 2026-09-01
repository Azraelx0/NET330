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

<img width="1226" height="548" alt="image" src="https://github.com/user-attachments/assets/e551bbfa-3037-411c-94d0-f46a5f32a807" />
