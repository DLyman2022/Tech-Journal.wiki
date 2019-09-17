* 9/16/2019 Lab 3, (Quick rundown for understanding): In this lab, we configured an operating system called CentOS, which is both open-source and already pre-built specifically for this lab. While it might have already been pre-built, we will have to configure it to make it both useful and manageable. 

## Prerequisite(s)
* Make sure you set your network/local adapter to the LAN under your name. (SYS255-B-LAN-matthew.stafford, etc) Also, make sure you are using dhcp01 when doing this to avoid any problems. 

# How to set a Static IP using CentOS
* When using the dhcp01 system, our IP Address and Netmask will be 10.0.5.3 and /24 respectively (10.0.5.3/24), with a similar gateway (10.0.5.2), similar DNS (10.0.5.5), a search domain of [your name].local, and a host name of dhcp01-[your-name].
* Now, there are two ways to do this, and one is more straight forward than the other. In our case, we are going to use the most straight forward method: nmtui. To access nmtui, type in that exact command into the CentOS command prompt, and doing so will send you exactly to that interface. You will then select your interface, and then go to IPv4 Configuration, and set it to the values displayed above. If you do not already have a search domain added, use that value as mentioned above-- but your name will impact what that value is.
* Once the above information is set, go to the 'Set system hostname' and set it to 'dhcp01-[your-name]'. Once all of those configurations are set, however, type in _systemct1 restart network_ , ifconfig to make sure everything is all set, and then 'exit'.

# Follow up
* Once everything has been done above, you will add a user with privileges. To add a user, use the  command 'useradd somename', and then 'passwd somename' to set that users password. If you want to add them to that group to make them privileged, use the command 'usermod -aG wheel somename'. Considering everything was done correctly, you should be able to ping systems in and outside of the 10.0.5.0/24 network-- test this out by pinging google.com, ad01-yourname, and fw01-yourname. To keep it simple, use ping -c1 before entering those values above.

* An additional thing to consider is how to add a user (A, AAAA) and a PTR record. We have done this before... and to recap how it was done, we are going to do a quick 'step by step'. 
* Instead of fw01, place dhcp01 in front of your name so it is not mixed up.
* Make sure you put in the associated IP address (10.0.5.3)
* Make sure the 'Create associated (PTR) record' is 