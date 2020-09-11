* 9/11/20 Lab 2-1: Subnet Design: Rundown of lab ==> The point of this lab was to not only design the addressing table we would be using (as we were only provided the VLAN numbers, VLAN names, and 'Hosts Needed') but to virtually start building that network in packet tracer by configuring numerous switches with specific VLANs, assigning IP addresses within the range of the VLAN's address, correctly wiring each device and configuring numerous ports-- and that is just to name a few. The end-goal is to make sure all devices-- regardless of east or west switch affiliation-- can make contact with one another.
----------------------------------------------------------------------------------------------------------------
## Prerequisites: Setup stage
* First things first: You can't just stick any ol' IP address into a table and expect it to work flawlessly, and I learned this the hard way the first time I created my 'Design Addressing' table. The smartest thing to do is rearrange the table so that the system with the greatest number of students is placed at the top, and the second-greatest will follow, as will the third-greatest until you have reached the VLAN with the fewest number of students. In our case, I had to start at VLAN 200 with 900 hosts, before going to VLAN 210 with 650 hosts, 450 hosts with VLAN 110, 250 hosts with VLAN 1, 200 hosts with VLAN 100, and 35 hosts for both VLANs 130 and 140. 

### Prerequisites met? Congratulations!
* You've met the prerequisite step(s)? Congratulations on the advantageous achievement! You are now ready to move onto the lab itself!
* Formulating the address table wasn't enough-- if you want the 'rubber to hit the road', you need to put that plan into action. 

***

## Step 1: Edge Configuration
* The first thing we need to do is look at the four edge switches-- two from the east and two from the west named East-Edge-01 and East-Edge-02 and West-Edge-01 and West-Edge-02 respectively. You must add VLANs to the VLAN database by clicking on any one of the four edge switches, and going towards the **Config** tab. From there, under 'Switching' you should see **VLAN Database**-- from there you will add both VLANs 100 and 110 to every edge switch. 
* Once you have completed that, you will add VLANs 130 and 140 ONLY to East-02 and West-02. From there, you will go to each edge switch and assign the VLANs to specific ports. You can do this one of two ways-- the far more tedious one-by-one method where you will assign the VLANs one at a time to the specific ports (example, VLAN 100 to ports 0/4-12), or by using a command in the Command Line Interface (CLI) tab.
* The commands are rather useful, and while it can be somewhat tedious if you're not careful, it saves you a LOT more time if you're successful. If you haven't used the CLI before, or you haven't used a CLI like this...
- If your switch is meant to be Switch# and it appears as Switch>, type in enable. If you want to get into a configuration state, type config once everything is set and you start using these evermore helpful commands.
- Command 1: This command allows you to configure multiple ports at once, so you don't have to go one-by-one:
--> General syntax (considering you are in config already): **interface range FastEthernet 0/x-y** (X being the starting number and Y being the final port ==> Example interface range FastEthernet 0/4-12)
* Once you have entered that command, and it now looks like (config-if-range): **switchport access vlan x** (instead of one-by-one this will configure the VLAN x (such as 100) for all of those ports you specified (0/4-12)) 
* When you want to exit the mode you are in (such as (config) or (config-if-range)), type 'exit' in to back up once. You will know which mode you are on based on the previous example I mentioned with Switch# and Switch>, which in the case of the West-Edge-01 switch that you will use plenty of times, you should see west-esw-01> or west-esw-01#, if you were in config it would look like west-esw-01(config)#, or if you were in config-if-range it would look like west-esw-01(config-if-range)#, and so on.

##Step 2: Configuring end user devices 
* Considering you set up everything else correctly, you will now begin to set PC IPs for the respective computers, as FacStaff (VLAN 100) PCs run with a gateway of 10.62.11.1, netmask of 255.255.255.0, and IP address in the range of 10.62.11.2-.254, the Student PCs (VLAN 110) run with a gateway of 10.62.8.1, netmask of 255.255.254.0, and IP addresses ranging from 10.62.8.2-.254, and the Lab01 and Lab02 devices will be running the following configurations: Gateway 10.62.12.1 for Lab01 and 10.62.12.65 for Lab02, netmask of 255.255.255.192 for both systems, and IPs ranging from 10.62.12.2-.62 for Lab01 and 10.62.12.66 for Lab02.


