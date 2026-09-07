### This lab will duplicate the following:

<img width="795" height="557" alt="image" src="https://github.com/user-attachments/assets/0e604c07-a042-4165-8ceb-2ae71d08d044" />

### Set up Router (This should be done already)

```enable
configure terminal

interface FastEthernet0/0
 description Link to Skiff Switch (192.168.1.0/24)
 ip address 192.168.1.1 255.255.255.0
 no shutdown
 exit

interface FastEthernet0/1
 description Link to Foster Switch (192.168.3.0/24)
 ip address 192.168.3.1 255.255.255.0
 ip helper-address 192.168.1.100
 no shutdown
 exit

end
write memory
```


### Set-up DHCP on Skiff Server (kali)

1. In a terminal run
```
sudo apt update
sudo apt install isc-dhcp-server
```
Note: If apt update fails on TLS/time errors fix clock with ```sudo date --set="yyyy-mm-dd hh:mm:ss"```

### On Skiff Switch (Disconnect kali server from ireland network)
1. Set static IP on eth0
```
sudo ip addr add 192.168.1.100/24 dev eth0
sudo ip link set eth0 up
ip addr show eth0
```
### On Skiff Server (kali)
1. Edit interface binding
```
sudo nano /etc/default/isc-dhcp-server
add/update line to # INTERFACESv4="eth0"
```

2. Edit dhcp scope config
```sudo nano /etc/dhcp/dhcpd.conf```
 - Add the following to bottom of conf
```
subnet 192.168.1.0 netmask 255.255.255.0 {
  range 192.168.1.200 192.168.1.205;
  option routers 192.168.1.1;
}
subnet 192.168.3.0 netmask 255.255.255.0 {
  range 192.168.3.200 192.168.3.205;
  option routers 192.168.3.1;
}
```
3. Start DHCP Server

Use the following commands as needed, shouldn't need restart
```
sudo systemctl start isc-dhcp-server
sudo systemctl restart isc-dhcp-server
sudo systemctl status isc-dhcp-server
```
### Add helper address to router on foster interface
```
enable
configure terminal

interface FastEthernet0/1
 ip helper-address 192.168.1.100
 exit

end
write memory
```
