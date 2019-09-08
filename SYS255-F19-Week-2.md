* 9/8/19: Lab 2: (Quick run-down for understanding) In this lab, we used Server Manager to create our own domain (@yourname, such as steve.mint@steve), configure our own servers, install Active Directory Domain Services (AD DS), and then configure our server to be the primary domain control for the domain we created. In addition, we used the DNS Manager to create a new host, and the Active Directory Domain Services to add both a named domain administration (your.name-adm) and named non-admin, non-privileged user account (your.name). Lastly, we would add our wks01 system to the domain that was created by us, and then later verify that this has happened on the AD01 system.

Disclaimer: Any reboot or installation will take a bit of time, so have some patience during the process.
## So how was it done?
* One of the first things that had to be accomplished before starting this lab was the prerequisites, just to make sure everything was fully-functional and not in need of repairs (yet). The prerequisites should include the ability for our WKS01 system to ping the champlain.edu address through the default gateway (fw01), and the network adapter should be set to our SYS255-LAN, rather than the WAN.
* Once this has been accomplished, we can start our AD01 system and configure it with an administrator password-- all while avoiding the usage of the product key. After this has been accomplished, we will open Server Manager and configure our settings for the **Local Server** as such by clicking Ethernet0:
1. Set IP address to 10.0.5.5
2. Set the netmask to 255.255.255.0 (/24)

3 and 4. Set the gateway and DNS to 10.0.5.2 (Please make sure fw01 is running, otherwise problems might persist).

5. If the option to allow your PC to become discover-able by other PC's pops up, select YES.

6. Make sure you set your computer name to AD01-yourname.
7. Reboot your system for all changes to apply to the system. 
* NOTE: If you would like to check both external connectivity and that your 'hostname' has been set correctly, use **whoami** and **ping**.

* After this has been accomplished, go back to the Server Manager, and click 'Manage', Add Roles and Features, and then select Active Directory Domain Services. You will be prompted with an 'Add Features' screen-- allow this-- and then allow it to install what needs to be installed. Once completed, we will configure our server and set it to be the primary domain controller for our domain (yourname.local as mentioned above).
* Create a new forest (once prompted) and make sure you use your first name for yourname.local portion, and make sure you set a DSRM password to recover the directory in case things get 'skunky' and errors persist. After this, you will run into a DNS error because 'local' is not a valid top level domain, but since we are using an internal domain, we will just run through installation and reboots 
