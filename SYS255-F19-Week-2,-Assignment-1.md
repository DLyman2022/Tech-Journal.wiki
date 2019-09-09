* 9/8/19 Lab 2, Assignment 1, dubbed "Lab 2.2": (Quick rundown for understanding) For this assignment, we used Wireshark on an elevated user (Domain admin, as described in the Lab 2 SYS255 F19 entry), and took a deeper look at the role of DNS. It would be hard to identify any type of problem if we did not know what was going on 'underneath the skin', especially if it relates to DNS. 

## What to do (Prerequisites) 
* If you do not already have Wireshark on your system, and you are attempting to do this assignment, install it by clicking [here](https://www.wireshark.org/). If you already have Wireshark installed, disregard this step.

## Here's a Deeper Look at DNS
* For this to work correctly, at least on the systems that have already been set up, make sure you open Wireshark AND an elevated command prompt on your WKS01 system. If you want to open an elevated command prompt, right click either Power Shell or Command Prompt, and hit 'run as administrator'.
* Disclaimer: Before you begin a capture on Wireshark, run 'ipconfig /flushdns' to flush out any Cached DNS records
* Once the previous command has been ran, begin a capture in Wireshark using Ethernet0, and run the following:
1. Ping a site that is non-existent (jimmy_abc.edu or some other fake website)
2. Ping a site that exists locally (such as fw01-jimmy, or whatever your name may be)
3. Ping an existing remote site (such as google.com, champlain.edu or youtube.com)
* After this has concluded, stop the capture.

## My findings from doing this Lab
* When I started this assignment, I was personally feeling like, "...Ok, what do I do now?". It wasn't until I noticed that the Destination IP addresses were similar in either case, either 10.0.5.100 or 10.0.5.5 depending on which one was being sent or received. I also had found that the destination ports were identical for 10.0.5.5-- port number 53 to be exact. 
* For 10.0.5.100, however, I had found that each port was different, and in that order (from start to finish), the ports were: 63012, 60240, 60241, 60242, 60907 and 61762. Each number was rather interesting, but it was found that they were either typically TCP or UDP, and this goes for any port between 49152 and 65535, or any port between 60000 and 61000. (This was based off the Dynamic, Private or Ephermeral ports portion of [Wikipedia](https://en.wikipedia.org/wiki/List_of_TCP_and_UDP_port_numbers))
* Regardless of my findings above, the protocol used for DNS traffic was UDP... and after some research I found that UDP is the primary port that DNS will use when serving requests, and when any DNS query is actually performed, there will be a single UDP request from us, and UDP reply from the server itself. 
* However, if the length of the overall answer exceeds a total of 512 bytes, and both the system and user support any sort of extension mechanism for DNS, it would be increasingly likely that larger UDP packets are used. However, if the latter is not true, the query will be sent again using TCP. This means that under certain circumstances, DNS will use a different protocol. (This information was from [here](https://support.microsoft.com/en-us/help/556000), give it a look!)
* Ever wanted to create a filter to narrow your search using Wireshark? If your answer was yes, go to the "Apply a display filter" setting and put in whatever you'd like to use to filter out packets so you aren't looking through and endless sea. By using this filter, you have become the "Moses" of finding DNS Packets using a DNS filter-- be careful though, because the filter portion is case sensitive. If your answer was no, then what are you doing here? Shoo!

## DNS Record Types (Common Types and the somewhat Obsolete)
* The information was provided by these sources:
- https://ns1.com/resources/dns-types-records-servers-and-queries
- https://en.wikipedia.org/wiki/List_of_DNS_record_types



* Name Server (NS) Records: These are here to specify that something in a DNS Zone, perhaps "sampletext.org", is delegated to a specific Authoritative Name Server, while also providing the address of that name server.
* Certificate Records (CERT Record): This record will store encryption certificates, verify the authenticity of the certificates that have either been sent or received by storing and providing that information.
* Text Record (TXT Record): This specific record will usually carry machine-readable data, including sender policy framework, into the DNS in ‘small doses’. However, it also provides the ability to associate some random text with a host, and any other human readable information for servers, networks, data centers, or any other variant of information. 
* Start of Authority (SOA Record): This record will appear at the beginning of a DNS zone file, and it will be able to indicate the Authoritative Name Server for the current DNS zone it is apart of. In addition to that, the contact details for the domain administrator, the domain serial number, and pertinent information regarding how frequently the DNS information for that specific zone should be refreshed.
* Location Record (LOC Record): This will specify a geographical location that is associated with a domain name, by means that include using the World Geodetic System (WGS) Latitude, Longitude and Altitude information in combination with the host, the sub-nets physical size and overall location accuracy. 
# Now for some of the obsolete record types...
* Address Prefix List (APL): This will specify lists of addresses for various address families. This could be in the format of CIDR (/xx, for example /24), or any other format that coincides with this specific DNS record type. However, it is experimental and is therefore it is obsolete by default since it does not have widespread usage. 
* Mail Destination (MD) and Mail Forwarder (MF): These two records are exactly how they sound-- one for forwarding information and one for getting mail to and from their destination. This has since been replaced, and therefore rendered obsolete, by the MX DNS record type, which specifies the mail server that is responsible for accepting email messages on behalf of a domain’s name.
* Well-known Services (WKS): This record was used to describe well-known services supported by a host, but it was not to be used in practice. It is a very straight-forward DNS record type, but it was declared as ‘not to be relied upon’ and therefore is technically obsolete as a result. 




