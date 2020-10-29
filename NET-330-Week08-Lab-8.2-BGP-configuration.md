* 10/28/20 Lab 8.2 Build-A-Network ==> BGP Configuration <Lab example for future configurations>
### First and Foremost...
* This builds on Lab 8.1, in which we only configured what was in Foster 202... prepare to have your socks blown off and scared beyond belief pre-Halloween because you're about to witness sheer terror: **BGP**
* So what needs to be done differently than what we did before? Simple... right? Yes and no-- simple in the sense it might be very copy-pasty but tedious in the sense you have a lot more than OSPF instances to create.
* The first thing we are going to do is work on getting the Vermont ISP up and running. Make sure that the interfaces have been configured before you do anything drastic (like setting up BPG routing), like 192.168.2.1 for FastEthernet0/1 and 192.168.1.1 for FastEthernet0/0 in Config, and make sure they have a mask of /30 (255.255.255.252).
## BGP Routing on Vermont ISP 
* Congratulations! Basic configuring of the interfaces has been achieved... now comes the fun part! The commands we are going to use for this specific setup are: **router bgp <AS_Number_for_Router>**, (while in config-router) **neighbor <peer.ip> remote-as <as-number-of-peer>**, and finally, (while also in config-router) **network <network-address> mask <subnet mask>** 
* For this system in particular, the commands are going to be: **router bgp 1010**, **neighbor 192.168.1.2 remote-as 2054**, **neighbor 192.168.2.2 remote-as 3033**, **network 192.168.1.0 mask 255.255.255.252**
, and **network 192.168.2.0 mask 255.255.255.252**.
## BGP Routing on Pacific ISP
* Same deal as before-- make sure those interfaces are set correctly! We can't send routes without them being correctly configured!
* The commands, sequentially, will be: **router bgp 2054**, **neighbor 192.168.1.1 remote-as 1010**, **neighbor 192.168.4.2 remote-as 5132**, **network 192.168.1.0 mask 255.255.255.252**, **network 192.168.3.0 mask 255.255.255.252**, **network 192.168.4.0 mask 255.255.255.252**. Just like what had been done before: The router command defines the router instance by number (in our case, 2054 for this router), we begin identifying peers (using the network addresses for those directly connected, which in the case above fall on the x.x.1.0, x.x.3.0 and x.x.4.0 networks) by using neighbor, and then advertising said networks within that AS by doing the network <network> mask <mask> command. 
* This device specifically requires more because more devices are directly connected to it (3 rather than just 2 or 1)... yet once we run these commands there is nothing more to do on this system as of right now. Everything beyond this point is going to be rather concise because of how the ISPs have been setup. 
## BGP Routing on Customer Company
* Deja Vu, right? Make sure the interfaces are configured correctly (if not already preconfigured).
* The commands, once again, sequentially are:  
**router bgp 5132**, **neighbor 192.168.4.1 remote-as 2054**, **network 192.168.4.0 mask 255.255.255.252**, **network 10.200.24.0 mask 255.255.255.0**-- the process should be like clockwork, but practice makes perfect in this completely tedious setup where we can't configure multiple devices/ports at one time.
## BGP Routing on Partner Company
* You don't need to hear again (but you will): CONFIGURE THOSE INTERFACES!
* The commands, in sequential order, are: **router bgp 34908**, **neighbor 192.168.3.1 remote-as 2054**, **network 192.168.3.0 mask 255.255.255.252**, **network 10.15.6.0 mask 255.255.255.0**.
### Final tests + Final Configuration Step 
* Configure BTV for BGP first, by running **router bgp 3033**, **neighbor 192.168.2.1 remote-as 1010**.
* Before we run the tests, we want to do the following on the BTV-Router, post BGP configuration: 
- 1. In CLI or the config tab, run 0.0.0.0 0.0.0.0 for 192.168.2.1, 
- 2. Then while in config-router for OSPF, run "default-information originate" to send default route to all other routers in the area.
- 3. Run (while in BGP config) "redistribute ospf 1" so that all of the routes in Foster 202 Company are advertised.
* After these steps, you will want to run **show ip route** or **sh ip route** on the Pacific ISP, Vermont ISP, and the BTV-Router while in Router#-- the result should be the network addresses for all systems in our overarching network-- if you see results that say otherwise, troubleshoot one step at a time!
* Also, make sure Customer PC is able to ping the Data-Center PC/Station-- if successful, congratulations and c'est la vie! Otherwise, troubleshoot, troubleshoot, troubleshoot! 