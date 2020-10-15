*10/15/20: Lab02 ==> Logging: Lab rundown: Configuring our Log01 server to store its logs, while configuring web01 and fw01 to send logs associated with authentication and authorization to that aforementioned log01 server. We will also install/configure splunk, too.
## Jumpbox
* For internal (default ports) -- Example: Inside the box
- SSH: 10.0.17.3
- Web: http:/10.0.17.3/sec350-FA20/
* For external (Viewportal, for example)
- SSH (port 2222) 192.168.4.32
- Web: http://192.168.4.32:8080/sec350-FA20/ 

## Log01: Log Organization
* In the previous lab we uncommented $ModLoad imudp and imtcp, and $UDPServerRun 514/$InputTCPServerRun 514 in the /etc/rsyslog.conf file-- the best thing to do here is re-comment them
* Use **wget -c http://10.0.17.3/sec350-FA20/03-sec350.conf** and make sure you are in the home directory when you do this. Afterward, restart the rsyslog service while you are on log01.
* Next, run logger -t SEC350 Testing from Web01 to Log0 with Custom Rsyslog Config while on web01-yourname

## Web01 authpriv logging
* On web01-yourname, make sure  you add authpriv.* to your sec350.conf file. The correct syntax should be authpriv.* @172.16.50.5 (which is your current log01 address), and follow this up with a **systemctl restart network** on web01 to 'activate' the changes. 
* When you go to rw01, try to SSH to <yourname>@172.16.50.3 (your web01 address)-- and type the wrong password at least one time, while you're at it. 
* Go back to log01-yourname as root (sudo -i to become root) and run **ls -l /var/log/remote-syslog/web01-yourname** and **cat /var/log/remote-syslog/web01-yourname/*sshd*.log** to show the failed root login.

## fw01 authpriv configuration
* The next step in our journey is to go to vyos@fw1-yourname (your fw1 system) and make sure you're in the configuration mode... while there run **set system syslog host 172.16.50.5 facility authpriv level info**, commit, and save. Log out until you are sent back to the login screen, and try to login once again but make a mistake at least one time.
* When you are on the log01 system, install the tree package using the following syntax (if in root) **yum install tree**, and then run **tree /var/log/remote-syslog/** to show the tree structure. Following this, run **cat /var/log/remote-syslog/fw1-yourname/*login.log** to view the log contents. 

### Splunk on log01
* Using your webserver whilst on log01, run **wget -c http://10.0.17.3/sec350-FA20/splunk-8.0.5.rpm** to get Splunk on log01, and (while still in root) **rpm -ivh splunk-8.0.5.rpm** to install it. You will then use **cd /opt/splunk/bin** and **./splunk start --accept-license** to start splunk. For good measure, also do **./splunk enable boot-start

## Configure log01's Firewall
* Use the firewall-cmd command on log01 to allow the Splunk WebUI port through the firewall (permanently). The command for this is **firewall-cmd --add-port=8000/tcp --permanent** (although, the --permanent may also be before the --add-port= portion, too). Run **firewall-cmd --reload** to make the changes and **firewall-cmd --list-all** to make sure the changes were committed. You should now be able to go to 172.16.50.5 on rw01.

### Adding Data to Splunk
* Settings --> Data Inputs --> Files and Directories --> New Local File and Directory
* /var/log/remote-syslog, with a source type of Operating System-> linux_messages_syslog, segment 4 (to get the hostname, in this case) and create a new index named remote-syslog. 
* When you go to search, you should be able to search index="remote-syslog" and find a plethora of logs in the process. 

### Enabling SSH login on fw01
* On fw1-yourname, while in config mode, **set service ssh listen-address 10.0.17.x (x being your assigned WAN interface IP)**, don't forget to commit and save. 

### Generating auth logs on vyOS and web01
* Using PuTTY, use the .32 address and port 2222 (refer to jumpbox at top of the page), and log in as your.name@cyber.local, and then use ssh vyos@10.0.17.x (get it wrong at least once), and then ssh yourname@172.16.50.3, and then run **logger -t SEC350 "SSH from SEC350.Cyber.Local -> FW01 -> WEB01"
* From here, you should be all set!
## Bonus!!
* adding named user admin to VyOS (set system login user <name> authentication plaintext-password '')
* Also run **set system login user name full-name 'FNAME LNAME'**
* While on the sec350 machine (jumpbox): ssh-keygen, ssh-copy-id name@fw1-name