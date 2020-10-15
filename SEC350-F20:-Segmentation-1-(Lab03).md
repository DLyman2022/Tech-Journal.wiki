* 10/15/20: Lab03 --> Segmentation 1 --> Lab rundown: The point of this lab is segmenting our network by adding a new firewall + network, whilst relocating our log01 server for better protection
## Configuring WKS01
* This machine is a Windows 10 VM, in which you will have the yourname-adm account added to the administrators group, whilst changing the hostname to wks01-yourname, setting the IPv4 Properties for the ethernet as so:
- IP Address: 172.16.150.50
- Netmask: 255.255.255.0
- Gateway: 172.16.150.2
- DNS: 172.16.150.2
* If during this process you see a message regarding your PC being discoverable by other PCs-- click yes! If you click no, it's not a very fun problem to fix.
## Fw01 - LAN Config
* Create a NAT source rule 15 for the LAN ([[SEC350 F20]] for reference), you should know that it works when you can do everything beyond a hostname command in the cmd.exe (command prompt), such as pinging the LAN gateway (172.16.150.2) and ping -n 1 champlain.edu. Additionally, on your new wks1, you should be able to access 172.16.50.3 web server.

## fw-mgmt config
* Outside of the box, make sure network adapter 1 is set to SEC350-LAN and if there is only one adapter, add a second one and set that one to SEC350-MGMT. Just like we did for fw1, set your eth0 to LAN (172.16.150.3/24) and eth1 to MGMT (172.16.200.2/28). Refer to [[SEC350 F20]] to see how this is done.
* Set the gateway next-hop and nameserver for fw01 to your fw01 LAN interface address. 

## Log01 config (the sequel)
* Switch the networks from DMZ to SEC350-MGMT outside the box, and change the IP address to 172.16.200.10, the gateway to 172.16.200.2 and the DNS to 172.16.200.2
## fw-mgmt NAT and DNS config
* Set a NAT source rule for the 200 network [[SEC350-F20]] and DNS forwarding for the MGMT Network
* Set hostname (do it the same way you did for the fw1 system)
* Set gateway and nameserver to 172.16.150.2.
* Once everything has been configured correctly, you should be able to ping the gateway, google.com, and traceroute champlain.edu

## fw01 Static Route
* On fw01/fw1, run the following command for a static route: **set protocols static route 172.16.200.0/28 next-hop 172.16.150.3**, commit and save. The web01 ping that failed earlier should work just fine. 

### Logging
* The IPs you set for log01 are now defunct, you want to change them to the new IP address (172.16.200.10), while configuring fw-mgmt to also send its logs to log01.

## Configuring mgmt01
* Make sure the network here is SEC350-MGMT outside the box, and that you change/add the following:
- hostname should be **mgmt01-yourname**
- account should be ** yourname-adm**, add them to the admin group
- IP should be 172.16.200.11, with a Netmask of 255.255.255.240, and a gateway/dns of 172.16.200.2.
* If all goes well, you should be able to run hostname and see mgmt01-yourname, a ping -n 1 google.com, nslookup champlain.edu and curl 172.16.50.3 (for the web01 server) 