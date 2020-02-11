* 2/10/2020 - Lab02 - CentOS 8 Test Flight - Quick Rundown For Understanding: The purpose of this lab is to use our new CentOS Version-- CentOS 8. Since we all will exist in the realm of IT, we will be responsible for interacting with numerous OSs-- some old, but the hope is that we are working with the potentially unstable, and hopefully new versions. Not all OSs work, but that's what we're here for. 

### Pre-requisites: Landing Gear Deployed
* Make sure the interface is changed from WAN to LAN, and make sure you use the correct default username (root) and password (Ch-- just kidding!). At some point, you will have to activate the web console with the following command: ***systemctl enable --now cockpit.socket***. 
### Network Config: Land-ho!
* Until then, however, make sure you configure the network with:
* Hostname = test-yourname, with a default IP of 10.0.5.123 (either through NMTUI or the config file, which should still be <text editor> /etc/sysconfig/network-scripts/ifcfg-ens192 )
* Gateway = 10.0.5.2 (Fw01)
* DNS = 10.0.5.5 
* Named account: Such as GWok or JEast (Firstinitial/LastName) (useradd username, and then passwd username to set the password)
* Use the command: usermod -aG wheel username ( Promote them to an admin ) 
* Deny root access: <text-editor> /etc/ssh/sshd_config --> Find #PermitRootLogin, Remove # and Change Yes to No.
* Reset the service to apply changes: systemctl sshd restart. If you wish to test this access, use something like PuTTY and enter in either test-damion or 10.0.5.123-- try to login as root first-- it should deny it. When you try to login as the named account (such as DLyman), you will be able to login with ease. 

## nmcli: Holy Moley
* This was-- and still is-- a headache. Unlike nmtui-- this is a command-line type of interface. The command is simple (post-man page), but it will take some time to get used to. 
* In my case (as people could have done this differently), I used nmcli con mod ens192 ipv4.address to change the ip from x.x.x.123 to x.x.x.234/24, and for safe measures, ipv4.dns to 10.0.5.5, ipv4.gateway 10.0.5.2 and autoconnect yes. (nmcli con mod ens192 belongs to each ipv4.x <ip-address> and autoconnect command) 
* nmcli con down ens192 will deactivate the connection, while nmcli con up ens192 will do the opposite. Run ifconfig ens192 to make sure everything was applied correctly, and nmcli device show <interface, such as ens192) to make sure everything was entered correctly. For safe measures, I also pinged every box on the network to make sure there weren't any errors along the way. 

## Cockpit: All Aboard! 
* Assuming everything was done correctly, make sure firewall-cmd --add-service=cockpit --permanent and firewall-cmd --reload are done to add the service (port 9090), so that you can access the cockpit interface: 10.0.5.234:9090 would be the site to access. You may also find it useful to do *yum install cockpit-dashboard* on both the test-yourname system, and the system you will monitor (web01-yourname). On web01-- do the same things above, but also *yum install cockpit*. 
* You will want to do systemctl start cockpit (and that --now command from the beginning), and systemctl enable cockpit, among many other things. To make sure everything is working, do whoami, hostname, and nslookup for cockpit-project.org, and ip addr from the terminal portion of the web application. 
* To join the test system to our domain, make sure you login as root, as the named account won't be able to do the **Join Domain** button, and enter all the pertinent information: Which domain, domain administrator, password, et cetera
* Now, to add the Domain Admins Group (for Windows), use the text editor of your choice, and do <t.editor> /etc/sudoers (as root) and go to the section that refers to running all commands-- the syntax for this is precise. 
* You will want to type in-- %<domain-anme>\\Domain\ Admins  ALL=(ALL)     ALL-- this works, and it perhaps the most correct way to do this. Once this is done, you can login as yourname-adm@yourname.local, and you should be able to run sudo -i, and run the id command from the terminal (10.0.5.234:9090/system/terminal). 

## Ta-Dah! 
* Now, lastly, to add the web01 system to the same dashboard-- the immediate hope is that you typed in everything that I mentioned on web01. If not, please do so. To add the server to the list, you will want to be on test-yourname, go the Servers tab (in the dashboard tab), and click that blue plus sign. From there, just enter the address for web01, and the color you wish web01 to be represented by, and you should be all set! 

## The additional stuff:  
 * Stuff to learn more about: 
* [[nmcli]]
* [[Cockpit]]
* [[CentOS 8]]