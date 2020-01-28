* 1/27/2020 - Lab01 - Network Management: Quick rundown for understanding: The purpose of this lab is to configure SNMP (Simple Network Monitoring Protocols) services on our fw01, web01, and ad01 systems. In addition, our network monitoring system that we are going to set up is called nmon01, and it will be used to query our systems for any SNMP properties. 

## The Prerequisites: Piece of Cake
* This lab assumes that you have already networked web01-- but if you haven't, use an IP of 10.0.5.200, a hostname of web01-yourname, a sudo user called 'yourname', a gateway of 10.0.5.2 and a DNS of 10.0.5.5. Also, if there is a requirement for a domain/search domain, add yourname.local. To add a user on a non-windows machine, use the ***useradd*** command, and to add a sudo user, use ***usermod -aG wheel username***.  
* Also, make sure you have DNS Entries for ad01, web01, fw01, and any of your other systems. 

### So, Your FW01's SNMP Service Needs To Be Configured? What Does That Mean?
* How would someone do this, you might ask? It's actually easier than it sounds. Remember that FW01 gui you used during the last lab? It's going to be re-introduced, but instead of working on anything regarding the firewall, go to the 'services' tab. When doing that, there should be some text representing SNMP. When you click it, you will be brought to the SNMP configuration page. 
* From there, enable the SNMP Daemon, change the System Location to wherever the system is located (For me, that would be Joyce), and change the System Contact to your name. You will want to pay special attention to the Read Community String-- it's going to act like a password-- and as passwords go, you don't want to forget them, or your life will be an utter mess down the road. Also, before saving and exiting the configuration page, bind your LAN interface. You will then be asked to restart the SNMP service-- which should be represented by a 'refresh' symbol, which will provide subtext saying 'Restart Device'.

## Configuring nmon01
* Assuming you had success on the last couple of steps, you will network nmon01 with very specific things. The first thing to set is the IP address, which will be 10.0.5.11, a standard (default) gateway of 10.0.5.2 (LAN), and a DNS of 10.0.5.5. You will also want to add the domain of your network in, too (as per yourname.local) in the search domain box. 
* Make sure the hostname is set as nmon01-your_name, and that you add nmon01 to the DNS on ad01 (through the Mgmt01 system). In addition, add a user (using useradd), make that user a sudo user (usermod -aG wheel username), and disable root SSH. To do this, especially on a Linux system, use the text-editor of your choice, and do <text_editor_of_your_choice_here> /etc/ssh/sshd_config. When you find PermitRootLogin, make sure you remove the # in front of it (so that it is no longer commented out), and change the 'Yes' to a 'no'. Make sure you restart sshd by using 'systemctl restart sshd'.
* If the mgmt01 system doesn't have PuTTY installed, you should definitely install it before moving on in this lab. 

## Installation and Testing of the SNMP Client on nmon01
* After the installation of PuTTY is complete, start the service, and type in 'nmon01-yourname', and then save it for later access. You will then ssh into the client (once you hit enter), and type in your password for that host. Once you're in, denoted by yourname@nmon01-yourname, type the command **sudo yum install net-snmp-utils**. You will then be able to complete the first deliverable by typing in 'snmpwalk -Os -c SYS265 -v2c fw01-yourname system'. You may find it wise to use nslookup for the address 10.0.5.2 to make sure of the name before running the command so that there aren't any problems. 

## Installing SNMPD (an SNMP Server) on web01
* You will also remotely manage web01 from here, just as you have done with nmon01. You can run multiple PuTTY sessions, so at this point, you'd type in web01, just as you did with nmon01, and you would type in the command **sudo yum install net-snmp-utils net-snmp**. Make sure you do this on web01-- I made the mistake of doing this on nmon01 and it was a long 15 minutes trying to figure out, 'Huh!? Why doesn't this work?!' before realizing it was on the wrong system. 
* You will want to edit the config file, but you will want to do **cp /etc/snmp/snmpd.conf /etc/snmp/snmpd2.conf** to copy the file, and then the original file can be altered in such a way that we can create an empty, blank template.
* We are going to use the text editor of our choice, and go to /etc/snmp/snmpd.conf, and type in the following: ( Each of these (- or a bullet point) will act as a new line )
- com2sec myNetwork 10.0.5.0/24 SYS265
- group myROGroup v2c myNetwork
- view all included .1 80
- access myROGroup "" any noauth exact all none none

* Once these have done, make sure you do systemctl start snmpd and systemctl enable snmpd. Run systemctl status snmpd to make sure there are no errors, and follow it up with firewall-cmd --add-port=161/upd --permanent OR firewall-cmd --add-service=snmp --permanent, and then a firewall-cmd --reload to reload the firewall. 
* Once completed, you should be able to do nslookup 10.0.5.200, and then the snmpwalk command. The command for web01 will look like this: **snmpwalk -Os -c SYS265 -v2c web01-yourname system**

## Installing the SNMP Service on AD01, SNMP Tools on MGMT01
* For AD01, you would do the following: Manage --> Add Roles and Features --> Server Selection --> ad01-damion.damion.local --> Features --> SNMP Service --> Install, and then you would allow it to take its course. 
* For MGMT01, you would do the following: Manage --> Add Roles and Features --> Server Selection --> mgmt01-damion.damion.local --> Features --> Remote Server Administration Tools --> Feature Administration Tools --> SNMP Tools --> Install, and just let it install. 

## Enabling Remote Management on AD01
* First thing's first-- go to the Server Dashboard, select AD01 and then 'Computer Management'. Notice that it won't work the first time through, but by going to powershell (as an administrator-- or atleast adm account), enter in EnterPSSession ad01-yourname.yourname.local, and then type in Set-NetFirewallRule -DisplayGroup "Remote Event Log Management". Going to the session a second time should fix the problem. 
* Once operational, you will go the Services and Applications tab --> Services, and right-click it to access all the juicy secrets by going to 'Properties'. From there, you are going to add SYS265 in the community names section (if not already present), and Accept SNMP Packets from these hosts-- but you will remove localhost and replace it with nmon01-yourname. Apply these settings and hit ok afterwards. You will be able to restart the SNMP Service afterwards, and you will be able to run that snmpwalk command for the ad01 system. Using that same command-- add ad01-yourname before system but after -v2c. 

## Capturing snmp packets between nmon01 and web01
** On Web01, run sudo tcpdump -i ens192 port 161 -c10 -AAA to start capturing anything coming from nmon01 (limited to 10 packets). On nmon01, run that previous query on web01, and web01 will begin to fill up with the 10 packets. Once this is done, you are all set to go!

# Stuff to Learn More About
* [[SNMP]]
* [[tcpdump]]
* [[snmpwalk]]
