## In this lab we are building the following network with actual hardware
<img width="795" height="557" alt="image" src="https://github.com/user-attachments/assets/73de3179-f9af-41a9-b129-ca73f871dfa5" />

### ROUTER SETUP COMMANDS

Show interfaces #Shows what the current interfaces ip addresses are

Enable 

Config

Interface fastethernet 0/0

Ip address 192.168.3.1 255.255.255.0

No shutdown

Exit

Exit

Show interfaces #Make sure changes are fixed 

Config 

Interface fastethernet 0/1

Ip address 192.168.1.1 255.255.255.0

No shutdown 

Exit

Exit

Show interfaces #Make sure changes are fixed 

Successful Ping:

<img width="975" height="1300" alt="image" src="https://github.com/user-attachments/assets/08a5325f-cb28-43f3-8919-5f46395611aa" />
