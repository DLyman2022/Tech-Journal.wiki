* 9/16/2019 Lab 3, (Quick rundown for understanding): In this lab, we configured an operating system called CentOS, which is both open-source and already pre-built specifically for this lab. While it might have already been pre-built, we will have to configure it to make it both useful and manageable. 

## Prerequisite(s)
* Make sure you set your network/local adapter to the LAN under your name. (SYS255-B-LAN-matthew.stafford, etc) Also, make sure you are using dhcp01 when doing this to avoid any problems. 

# How to set a Static IP using CentOS
* When using the dhcp01 system, our IP Address and Netmask will be 10.0.5.3 and /24 respectively (10.0.5.3/24), with a similar gateway (10.0.5.2), similar DNS (10.0.5.5), a search domain of [your name].local, and a host name of dhcp01-[your-name].
* Now, there are two ways to do this, and one is more straight forward than the other. In our case, we are going to use the most straight forward method: nmtui. To access nmtui, type in that exact command into the CentOS command prompt, and doing so will send you exactly to that interface. You will then select your interface, and then go to IPv4 Configuration, and set it to the values displayed above. If you do not already have a search domain added, use that value as mentioned above-- but your name will impact what that value is.
* Once the above information is set, go to the 'Set system hostname' and set it to 'dhcp01-[your-name]'. Once all of those configurations are set, however, type in _systemct1 restart network_ , ifconfig to make sure everything is all set, and then 'exit'.

# Follow up
* Once everything has been done above, you will add a user with privileges. To add a user, use the  command 'useradd somename', and then 'passwd somename' to set that users password. If you want to add them to that group to make them privileged, use the command 'usermod -aG wheel somename'. Considering everything was done correctly, you should be able to ping systems in and outside of the 10.0.5.0/24 network-- test this out by pinging google.com, ad01-yourname, and fw01-yourname. To keep it simple, use ping -c1 before entering those values above.

* An additional thing to consider is how to add a user (A, AAAA) and a PTR record on the AD01 system. We have done this before... and to recap how it was done, we are going to do a quick 'step by step'. 
* Instead of fw01, place dhcp01 in front of your name so it is not mixed up.
* Make sure you put in the associated IP address (10.0.5.3)
* Make sure the 'Create associated (PTR) record' has a check applied to it.
* If you want to check to make sure this worked out, ping dhcp01-your_name from the wks01 system.

# Remote Access (from the AD01 system)
* You can use PuTTy, however there is an SSH client within our Windows 10 client (Power Shell)
* To do this, put in 'ssh your_name@dhcp01-your_name', it will then ask you if you want to continue connecting to this source (type yes), and then you will put in the password for that user.
* If you would like further verification, run typical commands like 'hostname' or 'whoami' to make sure that you've logged in correctly.

* Everything after what we have above is purely experimental, and more of a 'learning experience' for commands and how to work around things. 

Items to Research 
* [[ifconfig]]
* [[Remote Access]]
* [[Linux]]
