* 10/28/20 Lab 7-1: OSPF Configuration ==> <Lab example for future configuration!>
- In the context of this assignment, we are going to configure OSPF for a small 4-router enterprise.
## First things first--- a little housekeeping
* One thing to note is that this system isn't automatically configured (as all things cannot be automatically configured-- we'd never learn doing things that way!)
* In context to our system:
* ***DISCLAIMER***: The placement of the network address, subnet mask, default gateway, and 'Router acting as Gateway' corresponds to the Network Names (For example, A, B, C, D, E correspond to 1, 2, 3, 4, 5, where 1 is A, A is 1, 2 is B, B is 2, et cetera, et cetera) and when referring to X, you can choose that digit, mine, for example, is x.62.x.x
* Network Names: Border-to-Data Center, East-Router2 to Data Center, DataCenter-to WestRouter4, East, West
* Network Addresses: 10.X.1.0, 10.X.1.20, 10.X.1.32, 10.X.20.0, 10.X.40.0
* Subnet Masks: 255.255.255.248, 255.255.255.252, 255.255.255.252, 255.255.255.0, 255.255.255.0
* Default Gateways: 10.X.1.1, 10.X.1.21, 10.X.1.33, 10.X.20.1, 10.X.40.1
* Router acting as Gateway: Border, East-Router, Date Center-Router, East-Router, West-Router 
* Once these have been completed, you will want to follow some strict guidelines when setting up your system: (At least, in context to mine...) The first portion is that when you are setting the default gateways on the routers, that you have GigabitEthernet0/1 as where the gateway is going to be set. DataCenter-Router3, for example, is 10.62.1.33 on my system. You'd do the same for the other Routers acting as Gateways, setting GigabitEthernet0/1 to whatever is specified under 'Default Gateways'-- of course, set it to the corresponding device. These are the steps I would follow when configuring the networks.
* Also, don't forget to set the East and West PCs to the appropriate network (as far as IP addresses and Gateway go!)

## Configuring OSPF 
* As hard as it may sound, it isn't all that bad once you get into it! The first thing you are going to do when configuring OSPF is creating the instance-- you will do this while in config mode so that the end result is #(config-router): **router ospf <instance_number>** (1 should be fine) 
* Once you have run that command, **network <network.address> <wildcard_mask> area 0** so that the system knows all of your directly connected networks**. For the network address, refer to the ones mentioned above. For the wildcard mask, however, you are going to flip the ones and the zeroes-- 255.255.255.0 becomes 0.0.0.255 (11111111.11111111.11111111.0 ==> 00000000.00000000.00000000.11111111) or 255.255.255.252 becomes 0.0.0.3 (11111111.11111111.11111111.11111100 ==> 00000000.00000000.00000000.00000011). In other words, for the .252 subnet mask, you would be putting 0.0.0.3 as the Wildcard mask.
* Example of the syntax in action: **network 10.62.1.20 0.0.0.3 area 0**
* The only router that is going to require the most is the Data Center router because it requires the networks x.x.40.0, x.x.1.0, and x.x.20.0 rather than just one over the other. Make sure everything gets configured correctly when running the command in config-router, because otherwise, you will want to troubleshoot where you went wrong by running Simulation. A minor tip for using Simulation, at least in the pinging sense, filter only ICMP by clicking Show All/None and Edit Filters to make sure the next test works...
### The Test... The Piece de Resistance 
* If everything else went according to plan, you should be just fine when pinging West PC from East PC... if you, however, unsuccessful, please use the simulation feature (Stopwatch) to see where the ping went wrong. The problems may vary and the solutions may be either complex or easy.
### If you want a challenge...
* Configure other services (DHCP) and/or create Networks... I didn't do this but if you wish to challenge yourself, take this chance!


	