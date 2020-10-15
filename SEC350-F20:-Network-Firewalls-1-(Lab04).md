* 10/15/20 - Lab04 --> Network Firewalls --> Lab rundown --> We are going shut down and manage traffic between the LAN, DMZ, WAN and MGMT Networks. 

# Prerequisites 
* Make sure the following can be done before you continue with the lab
- rw01 is able to both ping web01 and browse to web01
- web01 can ping wks01 (might have to create a firewall rule to allow the ICMP if you're unable to)
- web01 is able to ping log01
- log01 can ping both wks01 and web01
* If none of these work-- make sure they do before you even start the lab

## Configuring fw01 -- Deja Vu?
* On fw1, run the following commands:
- **set zone-policy zone WAN interface eth0**
- **set zone-policy zone DMZ interface eth1**
- **set zone-policy zone LAN interface eth2**
* This should drop all traffic between them, only log01 to wks01 should work.
## WAN and DMZ
* First things first, while still on fw1, run:
- **set firewall name WAN-to-DMZ default-action drop**
- **set firewall name WAN-to-DMZ enable-default-log**
- **set firewall name DMZ-to-WAN default-action drop**
- **set firewall name DMZ-to-WAN enable-default-log**
* Don't forget to also run:
- **set zone-policy zone DMZ from WAN firewall name WAN-to-DMZ**
- **set zone-policy zone WAN from DMZ firewall name DMZ-to-WAN**
* **COMMIT AND SAVE, DON'T YOU DARE FORGET IT!**
* Other rules that need to be set include (to allow HTTP traffic from the WAN to the DMZ):
- set firewall name WAN-to-DMZ rule 10 action accept 
- set firewall name WAN-to-DMZ rule 10 destination address 172.16.50.3
- set firewall name WAN-to-DMZ rule 10 destination port 80
- set firewall name WAN-to-DMZ rule 10 protocol tcp
- set firewall name WAN-to-DMZ rule 10 description "Allow WAN Access to Web01 HTTP"
* COMMIT AND SAVE
* Rules for the DMZ-to-WAN:
- set firewall name DMZ-to-WAN rule 1 action accept
- set firewall name DMZ-to-WAN rule 1 state established enable 
* Commit and Save
* To make sure things work, run (on rw01) **wget http://172.16.50.3/**-- even if you get a 403, 403 is still rather valid since it's coming from the server. 
## DMZ and LAN traffic
* DMZ-to-LAN rules
- set firewall name DMZ-to-LAN default-action drop
- set firewall name DMZ-to-LAN enable-default-log
* LAN-to-DMZ rules
- set firewall name LAN-to-DMZ default-action drop 
- set firewall name LAN-to-DMZ enable-default-log
* Commit and save, but also run the following afterward:
- set zone-policy zone LAN from DMZ firewall name DMZ-to-LAN
- set zone-police zone DMZ from LAN firewall name LAN-to-DMZ 
* and then you may run commit and save again. 
* Run logger -t testfw Web01-to-Log01, this should be dropped by the firewall (cat /var/log/messages | grep --color DPT=514 just to be sure) 
* Create a rule in DMZ-to-LAN to allow traffic through
- set firewall name DMZ-to-LAN rule 10 action accept
- set firewall name DMZ-to-LAN rule 10 destination address 172.16.200.10
- set firewall name DMZ-to-LAN rule 10 destination port 514
- set firewall name DMZ-to-LAN rule 10 protocol udp 
* COMMIT AND SAVE 
* Try that logger -t test again, and sudo ls /var/log/remote-syslog/web01-yourname on log01-yourname to make sure it exists. To find the specific log, run **sudo find /var/log/remote-syslog/web01-yourname -iname "*testfw*" -exec cat [] \;**
## LAN to DMZ
* For LAN-to-DMZ, you will want to create a firewall rule that allows 80/tcp from LAN to web01, whilst also creating a firewall rule on DMZ-to-LAN that allows established connections back through the firewall-- to make sure things are working, run 172.16.50.3 in the browser when on wks1.

## LAN-to-WAN 
* Associate this with the appropriate zone policy (LAN), and the setup for the rule is increasingly simple
- default-action drop
- enable-default-log 
- action accept (under rule 1)
* Commit and save

## WAN-to-LAN 
* This is even more daunting than the first-- you have to write a rule and associate it under the policy (WAN) while allowing established connections

## Creating LAN/MGMT Zones on fw-mgmt
* For the final portion, refer to [https://docs.google.com/document/d/19VfXUchEghMumX-pMmHDdewJnF3m8sApATK0srUq_q8/edit](https://docs.google.com/document/d/19VfXUchEghMumX-pMmHDdewJnF3m8sApATK0srUq_q8/edit) 
* Final test, browse to web01 (172.16.50.3) and ping google.com -n 1 through powershell-- if these work, congratulations, if they don't-- troubleshoot!
### Bonus 
* [https://docs.google.com/document/d/1eDqB6FU58E1J23hECvWqBEbKdKCZriE2G-uEYlCzsrg/edit#heading=h.9jm4cyat8sou](https://docs.google.com/document/d/1eDqB6FU58E1J23hECvWqBEbKdKCZriE2G-uEYlCzsrg/edit#heading=h.9jm4cyat8sou)
