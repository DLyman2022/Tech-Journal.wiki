* 10/2/2020 ==> Lab 5.1 Static NAT Configuration: Rundown of lab: As the title may allude, we are configuring Static NAT, our main goal here is to 'masquerade' the source IP-- which means we will use static 'mapping' of 50.0.0.1 for our private IP address of 10.0.0.2. Our primary task for this lab is to configure NAT on Router 1 (R1) so that the web server's local IP (10.0.02) is translated to a public address of 50.0.0.1.
* **NOTE**: This lab is far shorter than other labs covered in this tech journal, so it will be rather brief and will cover far less content-wise. 
### Configuration of Router Interfaces
* Unlike the switch we configured from, we will end up on Router> rather than Switch>... but enabling works all the same! The first command you will want to run is **enable**, and then you will want to run **configure terminal**, which can be shortened to **config t** so that you can configure from the terminal.
* Next, while in config mode, you can run **hostname R0** for Router R0 or **hostname R1** for Router R1, and in the case of either Router R1 or R0, you will run **interface fastethernet 0/0**. 
### Configure interface on Router 1
* Retelling the steps from the lab will help in the long run, so that it makes sense in just about as long!
* Now, for R1 we run the command **ip address 10.0.0.1 255.0.0.0** (general syntax is **ip address <address> <netmask>**), **no shutdown**, and then **exit**. Following this, you will run **interface serial 0/0/0** and run **ip address 20.0.0.2 255.0.0.0**-- the same syntax as fastethernet with the same two commands being ran afterwards.
### Configure interface on Router 0
* Now, for R0, it is very much the same process-- the only things that change are the IP addresses and what must be done on R0 after interface serial 0/0/0 and the IP address.
* For interface fastethernet 0/0 (**ip address 30.0.0.1 255.0.0.0**)
* For interface serial 0/0/0 (**ip address 20.0.0.1 255.0.0.0**)
* Here's where the steps are a bit different-- after the above address is entered, run **clock rate 64000**, **bandwidth 64**, **no shutdown** and **exit**.
## Tough... get ready for part 2!
### Configure Routing 
* For Router 1 (in config mode) ==> ip route 30.0.0.0 255.0.0.0 20.0.0.1 
* For Router 0 (in config mode) ==> ip route 50.0.0.0 255.0.0.0 20.0.0.2
* Given this, you should be able to ping 20.0.0.1 and 30.0.0.1, but not 10.0.0.2.
# Configure Static NAT on Router 1
* First things first-- define the inside and outside in regards to your NAT interfaces-- interface fastethernet 0/0 (while in config mode) **ip nat inside**, **exit** and on interface serial 0/0/0 (also while in config mode), **ip nat outside**.
* While we're here, we can also create the Static Rule (while in config). To do this, we will run **ip nat inside source static 10.0.0.2 50.0.0.1**.
 