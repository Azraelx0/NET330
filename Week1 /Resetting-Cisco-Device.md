# Lab Journal – Resetting a Switch/Router

## Website Used
- [Cisco: Password Recovery Procedure for the Catalyst 2900XL/3500XL Series Switches](https://www.cisco.com/c/en/us/support/docs/switches/catalyst-2950-series-switches/12040-pswdrec-2900xl.html)

## Steps Taken to Reset Device

1. Went to [putty.org](https://www.putty.org) and downloaded the latest version of PuTTY.
2. Plugged a USB-to-Serial cable into the USB port of the PC and the console port of the switch.
3. Ran the following commands:

```
1. flash_init
2. load_helper
3. dir flash:
4. rename flash:config.text flash:config.old
5. boot
6. n
7. en
8. rename flash:config.old flash:config.text
9. copy flash:config.text system:running-config

10. configure terminal
11. enable secret <new_secret_password>
12. enable password <new_enable_password>
13. line vty 0 15
14. password <new_vty_password>
15. login

16. line con 0
17. password <new_console_password>

18. write memory
```

4. Exited configuration mode and ran `write memory` to save the changes.
