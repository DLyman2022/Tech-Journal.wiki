*10/24/19: As the title might suggest, the main focus of this lab was configuring Apache after network connectivity has been established, and configuring the firewall-cmd portion of the lab, too. 

### Prerequisites
* Setting a STATIC IP-- DHCP is gone. This means that an IP, default gateway, Domain Name System address, and search domain. This applies more here than what we would do on a Windows system. 
### So, what is there to be done? 
* Set IP address to 10.0.5.4., and the prefix to 24 to represent /24
* Set default gateway to 10.0.5.2 (Firewall address)
* DNS = 10.0.5.6
* Domain = yourname.local (i.e, gary.local)
You can perform this one of two ways: nmtui, or manually (command line).
* If using nmtui, type that into whichever console you'd like-- it could be PowerShell or any other command line. From there, you'd use 'Edit Connection' and enter in what was mentioned above. 
* However, this is solely for network connectivity. 
* You can also use the config file method, which requires you to use vi/nano/vim and then [one of those choices] /etc/sysconfig/network-scripts/ifcfg-interface_name, which would be ens192 on our system. (complete thing to lookup would look like: nano/vi/vim /etc/sysconfig/network-scripts/ifcfg-ens192)
* From there, look for the correct values you would have to set, as mentioned in nmtui, and make sure the key 'BOOTPROTO=none' is addressed. 
* Coming from personal experience, I was baffled by the fact that all of the things I have asked to be set above were not actually set-- come to find out that the BOOTPROTO=dhcp, which we were no longer running on the system (at this time). This means my manual configuration of Static IP's meant nothing until I changed this specific field. Afterwards, I used systemctl restart network to apply these changes.
## Apache Installation
* I am sure that you might be wondering how this is all done, right? 
* First, install the httpd package by doing **yum install httpd**-- you should try doing this as root for the most success, you will be more likely to find a couple of errors if you do not. The alternative is using **sudo yum install httpd** . 
# Firewall-cmd Configuration
* Even once this is accomplished, it doesn't mean that we are done yet. We still need to do add either the ports or http and https services using firewall-cmd, using the --permanent flag to do just that. First things first, use **firewall-cmd --list-all** to see what's already set. If you want to add JUST the ports, do **firewall-cmd --permanent --add-port=80/tcp** and **firewall-cmd --permanent --add-port=443/tcp** for HTTP and HTTPS respectively. You can also use the permanent flag before or after the --add-port commands-- it's up to you.
* As for how the Services, we will use similar commands. For HTTP, we would do: **firewall-cmd --add-service=http --permanent**, and **firewall-cmd --add-service=https --permanent** for... HTTPS. Make sure you use firewall-cmd --reload to reload the firewall, and then firewall-cmd --list-all to make sure the changes have been applied. 
* While you are still here, make sure you enable and start httpd so that you can actually use Apache. You would use systemctl start httpd and systemctl enable httpd to make sure that it is 1) Started and 2) Enabled at boot. 

* That is everything I will be covering in regards to the topics presented-- but if you completed the steps above, it should be pretty easy to make sure things work from here.


