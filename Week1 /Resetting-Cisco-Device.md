# Lab Journal – Resetting a Switch/Router

## Website(s) Used
- [Cisco: Password Recovery Procedure for the Catalyst 2900XL/3500XL Series Switches](https://www.cisco.com/c/en/us/support/docs/switches/catalyst-2950-series-switches/12040-pswdrec-2900xl.html)

## Steps Taken to Reset Device

1. Went to [putty.org](https://www.putty.org) and downloaded the latest version of PuTTY.
2. Plugged a USB-to-Serial cable into the USB port of the PC and the console port of the switch.
3. Ran the following commands:

```
rename flash:config.text flash:config.old
boot
n
en
rename flash:config.old flash:config.text
copy flash:config.text system:running-config

configure terminal
enable secret badpassword
enable password badpassword
line vty 0 15
password <new_vty_password>
login

line con 0
password badpassword
```

4. Exited configuration mode and ran `write memory` to save the changes.
