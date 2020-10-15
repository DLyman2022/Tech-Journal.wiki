* 10/15/2020: Lab05 ==> Firewall 2 and Web Proxies (Quick rundown for understanding): Adding restrictions to web traffic, standardized timestamps, and enhance logging of failed firewall traffic so that we can easily analyze it.  

# First things first! Logging of firewall denied traffic
* On fw1, run **show system syslog host 172.16.200.10**, and make sure you add facility kern with the level debug. 
* Next, create a rule to allow web01 to update network time (123/udp) via the WAN, whilst allowing established traffic from the WAN to the DMZ
* This will look a little something like this:
- Rule for network time: 
* Make sure you have action accept, destination port 123 and protocol udp on DMZ to WAN, while you make a similar rule for established traffic on WAN to DMZ 
## Configure Proxy01
* First things first: Make sure you're on the SEC350-DMZ, and that you have an IP of 172.16.50.4/29, named sudoer account, hostname of proxy01-yourname, and configure it like web01 to send syslog to log01.
* Next, on firewall, do the following to allow temp HTTP from proxy01 to WAN:
- set firewall name DMZ-to-WAN rule 20 action accept
- set firewall name DMZ-to-WAN rule 20 description "Temp HTTP from proxy01 to WAN"
- set firewall name DMZ-to-WAN rule 20 destination port 80
- set firewall name DMZ-to-WAN rule 20 protocol tcp
- set firewall name DMZ-to-WAN rule 20 source address 172.16.50.4
* Unlike the other one, only commit this one but don't save it, use exit discard to delete the changes
* While you have this access, you should be able to run (under root) yum install squid
## proxy01 firewall
* For this, run systemctl start squid and systemctl enable squid, and firewall-cmd --add-service=squid --permanent (and then firewall-cmd --reload to accept the changes)
## Config Squid 
* Create a backup of the squid.conf file (probably squid.conf.bak), for configuring the file, refer to [https://docs.google.com/document/d/19XrNVTrvwK-uuoK_kkcS_IYYkCinAh_2vUP2D0WphUw/edit](https://docs.google.com/document/d/19XrNVTrvwK-uuoK_kkcS_IYYkCinAh_2vUP2D0WphUw/edit)
* Once you have completed this, you may enable and start the squid service

## Proxy01 rsyslog client configuration
* Just as we have done for other files, add user.notice, authpriv.* and local7.info @172.16.200.10 and restart rsyslog after you create it. 

## Config wks01 to use web proxy in the DMZ
* Configure proxy on the browser (refer to [https://docs.google.com/document/d/1eDqB6FU58E1J23hECvWqBEbKdKCZriE2G-uEYlCzsrg/edit#heading=h.9jm4cyat8sou](https://docs.google.com/document/d/1eDqB6FU58E1J23hECvWqBEbKdKCZriE2G-uEYlCzsrg/edit#heading=h.9jm4cyat8sou))
* On fw1, a LAN-to-DMZ rule needs to be created that: 
- allows destination address of the proxy server and 
- allows destination port (tcp) associated with squid (3128)
* Afterwards, on DMZ to WAN, create a rule (rule 20) that allows DMZ proxy-01 traffic to the WAN
- action accept, description "proxy outbound", protocol tcp, source address 172.16.50.4, once you save and commit this, try connecting to champlain.edu-- it should work this time around! 
## Moving towards the endgame, LAN-to-WAN Firewall Lockdown
* First, edit the /etc/yum.conf file on both web01 and log01, and add #SEC350 -->
- proxy=http://172.16.50.4:3128
* and make sure you comment out all the mirrorlists (adding #) whilst uncommenting the baseurl lines from the /etc/yum.repos.d/CentOS-Base.repo. Once you have done this, run yum clean all and yum search wireshark



