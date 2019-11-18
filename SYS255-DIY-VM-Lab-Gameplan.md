* Disclaimer: You must be on a cyber.local machine to access these files. You will want to go the C:\ Drive, find "VMs", and look for OpenSense, Server 2019 Base GUI, a Windows-10 system, and the Cent7_F19 VMs. 

* For CentOS7-- if it is set to UEFI during the PXE Boot, set it to BIOS to rectify the problem. 

# Initial Setup
* The Firewall (OpenSense) should set the WAN adapter (1st) to 'Bridged' and the LAN adapter (2nd) to VMnet6.
* From there, set the LAN interface to 10.0.6.2/24, without the need for an upstream gateway, IPv6 or DHCP server, but keep the HTTPS web configuration. (Other portions of this will be set up later)

* For the WKS (Windows 10) system, set the VMnet to VMnet6, as to follow the LAN adapter. There isn't much you need to do, besides setting an IP address. Once you get to the OpenSense Firewall through the web gui configuration screen, make sure you set it to be Hostname = opensense, Domain = yourname.local, and the same configurations from our first lab (Lab01). 
* Once this has all been accomplished, we are going to browse to www.champlain.edu on our WKS03 system to test and make sure our network is up and running. Before moving on, make sure you update your Firewall by clicking on 'Check for Updates' under the tabs of Lobby --> Dashboard. It will take a little time to complete-- but this is better than a LOT of time. 
* If you can, screenshot this-- but power down first, so it doesn't capture a live system. 

# Deja Vu?
* For our ad03 system (Server 2016/19), you might want to add some RAM to make the server happy, and when it comes time, we will make sure that we accomplish these goals. Firstly, set the hostname of your system to ad03-yourname, and then follow this up with an IP address of 10.0.6.6, with a netmask of 255.255.255.0 (/24), and then our DNS and gateway of 10.0.6.2 (our firewall).
* Once this is completed, install the ADDS role, and add a Domain/new forest name that would become the 'yourname.local' domain, such as gary.local. Create a set of two users, too-- a named domain user (i.e, frank) and a domain admin user (i.e, frank.frankerson-adm) and add them to the domain users group. Go to your DNS and make sure you add records for the hosts that currently exists--A and PTR records, including the R.L.Z for all 10.0.6.X addresses. For the A and PTR records, add them for: opensense-yourname, your dhcp03-yourname, and ad03-yourname (this will require just the PTR record). 

# The DHCP03 system
* Default username/password will be root/Ch@mpl@1n!18, however if the password fails use Ch@mpl@1n!19.
* Hostname = dhcp03-yourname, IP ==> 10.0.6.66, Netmask ==> 255.255.255.0 (/24), gateway ==> 10.0.6.2, DNS ==> 10.0.6.6 (AD03 system), search domain ==> yourname.local, create a sudo user called yourname (adduser name, passwd name, usermod -aG wheel name). The DHCP Pool should be set 200 to 225.