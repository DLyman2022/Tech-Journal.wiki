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
* Assuming everything was done correctly, make sure firewall-cmd --add-service=cockpit --permanent and firewall-cmd --reload are done to add the service (port 9090), so that you can access the cockpit interface: 10.0.5.234:9090 would be the site to access. You may also find it useful to do *yum install cockpit-dashboard* on both the test-yourname system, and the system you will monitor (web01-yourname). On web01-- do the same things above, but also *yum install cockpit*. You will want to do systemctl start cockpit (and that --now command from the beginning), and systemctl enable cockpit, among many other things. To make sure everything is working, do whoami, hostname, and nslookup for cockpit-project.org, and ip addr from the terminal portion of the web application. 
 
