* 2/12/2021: Lab 2.2: NMAP Timing and Port Options ==> This lab is meant to have us understand how we can use NMAP and NMAP options to our advantage.
* Disclaimer: This will be less a step-by-step and more of an informational page.
## Running the scans
* To begin, we were to make a list of live hosts based on the network of 192.168.4.240/28 network-- although it isn't an easy task because any number of options may/may not work. Some of the ones I used included:
- (sudo) nmap -g -PS -F 192.168.4.240/28
- (sudo) nmap -PS -F 192.168.4.240/28
- (sudo) nmap -PE -PS -F 192.168.4.240/28
- (sudo) nmap -PE -PS -F 192.168.4.240/28 --reason
- (sudo) nmap -PE -PS -F -vv 192.168.4.240/28 --reason
- The following switches do the following:
- -PE ==> ICMP Echo Request
- -PS ==> TCP SYN Host discovery (for ports) 
- -F ==> Fast mode, used to scan fewer ports than the default
- -g ==> Used a given port number (acts as a source port)
- -v ==> Increased verbosity level (-vv for even more) 
- --reason ==> Displays why port is in a particular state (open, closed, filtered, etc)
- (not mentioned here, but still important) -Pn ==> All hosts are treated as if they were online/up. 
## Second set of scans 
* Using the -iL switch, you would use the syntax of: (sudo) nmap -F -iL <filename, preferably .txt>, which when done correctly should look something like: sudo nmap -F -iL livehost2.txt, the file, of course, is best made using the text editor of your choice and naming it something along the lines of livehost.txt . 
- The -iL switch has you specify a filename, rather than an IP it will sift through-- you give it the IPs to work with.
## Third set of scans
* Now, assuming we are only testing for any 80/tcp ports, filtered or open, the correct syntax would be: sudo nmap -PS -p 80 -Pn -iL livehost2.txt (-p ==> Allows it to only scan specified ports)
* However if you just wanted the ones that are specified open, run sudo nmap -PS -p 80 -iL livehost2.txt or w/e your filename is called.
## Fourth set of scans and beyond
* To run OS detection scans, use the same syntax as listed (although your IPs can be different) ==> sudo nmap -F (fast scan) -O (OS Detection) 192.168.4.241,243,246
* The -p option can act as a range, or a set of particular ports. The range would look like x-y while the set would look like x,y. Also, in conjunction with -O, you can use -p and -sV to find that particular service/service version is running by using sudo nmap -p <port.number> -sV <IP Address> -Pn (Or you can omit the -Pn and run it like normal)
* Also, without forgetting-- don't forget about fping! The correct syntax for fping is ==> fping -g <network.ip/mask>, and you can ping sweep an entire network to see what is alive and/or unreachable!  