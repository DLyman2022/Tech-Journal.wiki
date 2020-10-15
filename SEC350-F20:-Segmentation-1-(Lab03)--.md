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