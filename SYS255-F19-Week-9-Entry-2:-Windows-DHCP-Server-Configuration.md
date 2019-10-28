* 10/27/2019, Windows DHCP Server Configuration Lab: In this lab, we are going to configure DHCP in Windows, as our DHCP02 system no longer exists.

### No DHCP? No problem
* We can't do yum install dhcp-- Windows doesn't function the same way that Linux would. Instead, we are going to have to do the following to make sure everything works out. 
* Firstly, use the 'powershell' command on the FS01-system. 
* From there, use the Install-WindowsFeature DHCP command, while including -IncludeManagementTools to include DHCP Management Tools. This really helps-- because while you can just configure this on the Active Directory system (AD02), this is one of the easier things to do. Worst case scenario, you have to add it by adding roles and services.
* After that, use Add-DhcpServerv4Scope -Name "Internal", which will prompt you a with -StartRange and -EndRange-- we want -StartRange to be 10.0.5.100 and EndRange to be 10.0.5.150, to be pretty identical to our previous DHCP server. Also, SubnetMask [DottedMask] will be 255.255.255.0, rather than just doing /24.
* Next, we want to set the network settings for DHCP using Set-DHCPServerv4OptionValue -DNSServer [dnsIP=10.0.5.6] -DNSDomain [yourname.local] -Router 10.0.5.2. An example of what a completed command of this caliber would look like:
**Set-DHCPServerv4OptionValue -DNSServer 10.0.5.6 -DNSDomain jimmy.local -Router 10.0.5.2**
* Lastly, we want to use #Get-DHCPServerv4lease -ScopeID IP (should be 10.0.5.150 for WKS02) to view existing (current) leases, and Get-DHCPServerV4Scope to see the Scope ID. 
* Considering everything was done correctly, there should be no issue. 
### Some things to check
* Make sure you can check the lease on wks-assessment from the AD system through the DHCP Manager tool-- you may or may not have to add it manually by getting a couple of roles and services. If DHCP Manager isn't showing up, you should add the following: Remote Server Administration Tools (IF not already done), and then the DHCP Server Tools portion from Role Administration Tools. 
* After it downloads, make sure you have the correct credentials to finish the configuration processes, and then when you look at either Tools -> DHCP or DHCP, FS01-[yourname] --> Right-click, and then DHCP Manager. If you are able to do this, everything has been installed correctly. Additionally, if you can see the lease for wks-assessment, you should be all set.

