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
 
