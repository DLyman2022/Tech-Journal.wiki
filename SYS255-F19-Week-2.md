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
* Create a new forest (once prompted) and make sure you use your first name for yourname.local portion, and make sure you set a DSRM password to recover the directory in case things get 'skunky' and errors persist. After this, you will run into a DNS error because 'local' is not a valid top level domain, but since we are using an internal domain, we will just run through installation and reboots.
## Adding a DNS Record
* Following the completion of both the reboot and installation, make sure you login as a DOMAIN Administrator rather than a local one. This is where we will, as the title suggests, add a DNS record. To do this, we will select the DNS tab in Server Manager, and then DNS Manager by right-clicking the server name (AD-yourname). From this point, we will create a new host (for fw01) by right-clicking our new domain under the 'Forward Lookup Zones' tab. From there, select 'New Host (A or AAAA)', and then apply all pertinent information. 
- Make sure fw01 is placed first before your name
- 10.0.5.2 is the associated IP address to the host
- Make sure you check 'Create associated pointer (PTR) record'
* We will get an 'error' of sorts, which means we must set our Reverse DNS, because while we are now capable of resolving a host by its host name, the latter is not true-- at least not yet. To fix this problem, go back to the DNS manager and create a new zone, set the Network ID to 10.0.5 by default, and then go back to the properties of your host and update the PTR record.

## Create Named Domain Users on ad01
* This is the fun (and somewhat tedious) part of the lab, which involves us to create a named domain administrator and named non-privileged user account, which will be first.last-adm and first.last respectively. The first.last-adm will be added to the 'Domain Admins' group and will be the only one of our two users to be added to that group. This might take some time to do, but not too much time overall-- setting things up might take some time, but creating the users should be easy to do.

## Preparing the WKS01 system to join named domain
* Disclaimer: For this portion, we will be on the WKS01 system.
* Remember when we altered the properties for IPv4 in Lab 1? Well now, we are going to change the preffered DNS server section from 10.0.5.2 to 10.0.5.5. If we want to make sure everything is looking good so far, use the nslookup command and use 10.0.5.2 first and then fw01-yourname.yourname.local, and then ping that same address and domain to make sure that the connectivity is there.

## Joining the WKSO1 system to our named domain
* If you neglected the step that involves changing the host name of your system, then please do so now using wks01 (e.g wks01-bill). In addition, change your 'member of' from WORKGROUP to whatever your domain is named. Once successful, you will be prompted to put in your administrator password (the one for AD01), 
and you will be welcomed into your domain.

If everything has gone well, you have successfully completed the lab and have made your mark! Congratulations! 

* Reflection Portion/Terms and/or Steps that caused confusion

1. I had never used Server Manager before, so it was a bit of a hectic start because my brain immediately turned itself off. When asked to change those configurations, I was not sure on how I was going to do it, but after quickly checking each option this was quickly resolved. It did take some time to get used to, and it most certainly took some time to initially configure. Without any prior experience, I was lost, but I found my way eventually and I was pleased with the end result-- I might be a beginner now but I should better off the next time around.

2. Secondly, I was hesitant when setting everything up with the Active Directory Domain Services, because I was afraid of breaking something early in-- creating an obstacle that might be hard to overcome early on-- but after going with my gut, it all worked out in the end. After following the directions, however, it became apparent that we are encouraged to try to break what we have built up, because we can [potentially] fix it with ease. In addition, I have never heard of a forest, at least in computer terms, but I figured that if we are dealing with 'trees', a domain forest would only make sense. While unfamiliar at first, everything is starting to make a reasonable amount of sense as time went on and additional steps were performed.  

3. Lastly, I have never used the DNS Manager, so everything about it was foggy to me, even with directions. This included everything from how to create a new host to making sure the reverse DNS was set correctly, but it definitely came around and I can understand why we use it, but not exactly 'how' and 'when' we should use it. The DNS Manager is pretty useful, and that we should definitely learn how to use it (as this Lab hoped to demonstrate), and the next time I use it, the fog should be lifted and it shouldn't seem as 'foreign' of a concept and idea.

Items to research
* [[DNS]]
* [[Active Directory]]
* [[whoami]]
* [[hostname]]
* [[nslookup]]

