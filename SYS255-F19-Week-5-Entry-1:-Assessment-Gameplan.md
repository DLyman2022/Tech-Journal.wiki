## Goal(s) of the assessment:
* Configure firewall
* Domain Controller (Already has ADDS installed, but not configured yet)
* DHCP Server
* Join a workstation to the domain and network through DHCP
 
# To (probably) tired Individual: Expect different IP fields.

* Disclaimer: This is pretty much going to be a text wall of my SYS255-F19 journal entries (More of the Lab aspect than anything else... not all assignments will be included, but some of the entries may come in handy...) Is this the most efficient way to handle things? Not really. Is it how I've used it up to the point? Yes. I will exempt unnecessary information (reflections, terms to research, et cetera), but I plan to use most of what I have entered in thus far. 

### Configure Firewall
* Make sure the first network adapter is assigned to the WAN, whilst the second is set to LAN-[yourname], i.e, LAN-damionlyman or LAN-hermionegranger.
* Afterwards, I observed that the WAN and LAN were missing either their network configuration information, or they contained a default IP address, which would be quite incorrect to be set to.
* After the preliminary step was out of the way, the interfaces had to be assigned. In our case, WAN was reconfigured to em0 and LAN was reconfigured to em1, instead of WAN = em1 and LAN = em0. 

* In this step, the y and N/n and Y are case sensitive, so be careful!) Step two requires us to set up our interface IP addresses, and we start promptly with em0 network (WAN), but we are going to deny the usage of DHCP to configure the WAN IPv4 address, because we are going to instead add our own personalized address.
* This address is in the style of '10.0.17.x', where the 'x' is apart of our own assigned /24 octets (10.0.17.129, in my case). Following this, We are going to use a 24-bit subnet mask (255.255.255.0), while we use 10.0.17.2 as our upstream gateway, and our IPv4 name server.
* We will not use IPv6, so we are going to respond no in regards to DHCP, and then 'enter' to bypass the configuration and respond no for the following step so that we can use HTTPS instead of HTTP.
* For em1, our LAN network, configuration isn't necessarily any different-- we won't use DHCP, but our LAN IP Address is going to be same for everyone (10.0.5.2). We are also going to use a 24-bit subnet mask (255.255.255.0), but we will not have an upstream LAN gateway since we are already the gateway for the LAN. We will also disregard the usage of DHCP, IPv6 configuration, a LAN DHCP Server, and we will not revert to HTTP. Once completed, we can use the Windows 10 client.

## Windows 10 - wks01 system
* As long as we have access, this should be easy to do... 
* Unlike what was used in previous segment, all we are going to do is make sure our computer is not obtaining an IP address automatically... we are going to set it up with the following information by going to Ethernet settings, and then the adapter for the Ethernet. Go to IPv4 properties and enter the following: 
* IP address = 10.0.5.100
* Subnet mask = 255.255.255.0
* Default gateway = 10.0.5.2, Which will also act as our preferred DNS server. Once this is set up, we can do our fw01 gui configuration.
( Make sure you close the properties, and apply them-- otherwise it will not apply them and you will be stuck trying to figure out why. )

## FW01 Gui Configuration
*At this point, we will want to use the same password and username that we used to login to OpnSense originally, and then make sure that the correct information is entered. 
* In the System Wizard: General Information

* Hostname = fw1-yourname (different for everyone)
* Domain: yourname.local 
* In the System Wizard: Configure WAN Interface
 Make sure that RFC1918 Networks have the option to Uncheck "Block private networks for entering via WAN" 
* Lastly, in System Wizard: Set Root Password.
* ***Set your password and Do. NOT. Forget. It.***

# Part 2: Domain Controller Configuration
* NOTE: ADDS is installed, but it has not yet been configured.

* One of the first things that had to be accomplished before starting this lab was the prerequisites, just to make sure everything was fully-functional and not in need of repairs (yet). The prerequisites should include the ability for our WKS01 system to ping the champlain.edu address through the default gateway (fw01), and the network adapter should be set to our SYS255-LAN, rather than the WAN.

* Once this has been accomplished, we can start our AD01 system and configure it with an administrator password-- all while avoiding the usage of the product key. After this has been accomplished, we will open Server Manager and configure our settings for the Local Server as such by clicking Ethernet0:
1. Set IP address to 10.0.5.5
2. Set the netmask to 255.255.255.0 (/24)
3 and 4. Set Gateway and DNS to 10.0.5.2 (While fw01 is running... otherwise there may be problems.
5. If you receive the option to allow your PC to become discoverable, select 'Yes'
6. Make sure you have set your computer name to AD01-[yourname].
7. Reboot your system for all changes to apply to the system.

*NOTE: If you would like to check both external connectivity and that your 'hostname' has been set correctly, use whoami and ping.

* After this has been accomplished, go back to the Server Manager, and click 'Manage', Add Roles and Features, and then select Active Directory Domain Services. You will be prompted with an 'Add Features' screen-- allow this-- and then allow it to install what needs to be installed. Once completed, we will configure our server and set it to be the primary domain controller for our domain (yourname.local as mentioned above). 

* Create a new forest (once prompted) and make sure you use your first name for yourname.local portion, and make sure you set a DSRM password to recover the directory in case things get 'skunky' and errors persist. After this, you will run into a DNS error because 'local' is not a valid top level domain, but since we are using an internal domain, we will just run through installation and reboots.

## Adding a DNS Record

* Following the completion of both the reboot and installation, make sure you login as a DOMAIN Administrator rather than a local one. This is where we will, as the title suggests, add a DNS record. To do this, we will select the DNS tab in Server Manager, and then DNS Manager by right-clicking the server name (AD-yourname). From this point, we will create a new host (for fw01) by right-clicking our new domain under the 'Forward Lookup Zones' tab. From there, select 'New Host (A or AAAA)', and then apply all pertinent information.
* Make sure fw01 is placed first before your name
* 10.0.5.2 is the associated IP address to the host
* Make sure you check 'Create associated pointer (PTR) record'
* We will get an 'error' of sorts, which means we must set our Reverse DNS, because while we are now capable of resolving a host by its host name, the latter is not true-- at least not yet. To fix this problem, go back to the DNS manager and create a new zone, set the Network ID to 10.0.5 by default, and then go back to the properties of your host and update the PTR record.

## Preparing the WKS01 system to join the named domain 
* Disclaimer: For this portion, we will be on the WKS01 system.
* Remember when we altered the properties for IPv4 in Lab 1? Well now, we are going to change the preffered DNS server section from 10.0.5.2 to 10.0.5.5. If we want to make sure everything is looking good so far, use the nslookup command and use 10.0.5.2 first and then fw01-yourname.yourname.local, and then ping that same address and domain to make sure that the connectivity is there

## Joining the WKS01 system to our named domain
* If you neglected the step that involves changing the host name of your system, then please do so now using wks01 (e.g wks01-bill). In addition, change your 'member of' from WORKGROUP to whatever your domain is named. Once successful, you will be prompted to put in your administrator password (the one for AD01), and you will be welcomed into your domain.

## Prerequisites 
* Make sure you set your network/local adapter to the LAN under your name. (SYS255-B-LAN-matthew.stafford, etc) Also, make sure you are using dhcp01 when doing this to avoid any problems.

# How to set a Static IP using CentOS
* When using the dhcp01 system, our IP Address and Netmask will be 10.0.5.3 and /24 respectively (10.0.5.3/24), with a similar gateway (10.0.5.2), similar DNS (10.0.5.5), a search domain of [your name].local, and a host name of dhcp01-[your-name].
* Now, there are two ways to do this, and one is more straight forward than the other. In our case, we are going to use the most straight forward method: nmtui. To access nmtui, type in that exact command into the CentOS command prompt, and doing so will send you exactly to that interface. You will then select your interface, and then go to IPv4 Configuration, and set it to the values displayed above. If you do not already have a search domain added, use that value as mentioned above-- but your name will impact what that value is.
* Once the above information is set, go to the 'Set system hostname' and set it to 'dhcp01-[your-name]'. Once all of those configurations are set, however, type in systemct1 restart network , ifconfig to make sure everything is all set, and then 'exit'.

## Follow up
* Once everything has been done above, you will add a user with privileges. To add a user, use the command 'useradd somename', and then 'passwd somename' to set that users password. If you want to add them to that group to make them privileged, use the command 'usermod -aG wheel somename'. Considering everything was done correctly, you should be able to ping systems in and outside of the 10.0.5.0/24 network-- test this out by pinging google.com, ad01-yourname, and fw01-yourname. To keep it simple, use ping -c1 before entering those values above.
* An additional thing to consider is how to add a user (A, AAAA) and a PTR record on the AD01 system. We have done this before... and to recap how it was done, we are going to do a quick 'step by step'.
* Instead of fw01, place dhcp01 in front of your name so it is not mixed up.
* Make sure you put in the associated IP address (10.0.5.3)
* Make sure the 'Create associated (PTR) record' has a check applied to it.
* If you want to check to make sure this worked out, ping dhcp01-your_name from the wks01 system.

## Remote Access (from the AD01 System)
 
* You can use PuTTy, however there is an SSH client within our Windows 10 client (Power Shell)-- I would recommend PuTTy because it flows a LOT better than Power Shell
* To do this, put in 'ssh your_name@dhcp01-your_name', it will then ask you if you want to continue connecting to this source (type yes), and then you will put in the password for that user.
* If you would like further verification, run typical commands like 'hostname' or 'whoami' to make sure that you've logged in correctly.
* Everything after what we have above is purely experimental, and more of a 'learning experience' for commands and how to work around things.

# Linux Commands (How To's)
* The first command we will look at is the cp, or 'copy command'. This can copy files and directories, but in a specific manner (An example is 'cp [object in question, which is /etc/hosts, and [Destination]']. Another prime example is cp /etc/hosts --> /home/your_name/sys255/assignments, which will copy the 'first' to the 'second'.

* If you want to check this, use the 'tree' command-- if successful, you will find the hosts file under the assignment directory.

* The next two commands are for text editors. The first involves nano, which is done by using nano /home/ and then whatever directory the file is located in. The second is vi/vim, which is done by doing a quite similar tactic of vi or vim /home/somename/etc.

* If you want to add a user account, AND set a password for that user account, use the useradd and passwd user_of_choice commands. Useradd, as it might imply, can add a user given that you give them a name (thickmint). Doing so will create the user 'thickmint', but if you want to set a password for them, do passwd thickmint, which will then allow you to create a password for that account.

* Lastly, we are going to cover the commands that help us gain information on a specific command AND on users that would be currently logged into the computer at a given time.

* The undisputed king, in my book, involving the discovery of more information regarding certain commands is 'info'. How it works is using 'info' and some other command, such as 'info vim', 'info tree', 'info nano', or 'info pwd'. It is an extremely useful command if you want to learn more about other commands.

* There are a wide variety of commands that could tell you who you are logged in as, such as 'who', 'whoami', or 'hostname'-- they all give you pertinent information. However, if you wanted more information, you should use 'w' to find out who is logged in, what they are doing and when they last logged in.

* ( This portion is dedicated to commands in Linux, most of which I was fairly unaware of until recently)

pwd - This command will show you the present working directory, such as /home/your_name.

cd - This command will allow you to traverse/travel through directories. If you would like to go through multiple directories (given that you know their name), you can do cd /home/sample/etc. You can also use 'cd ~' to go to the home directory.

mkdir - Use this command to make a directory (when instructed), such as 'mkdir assignment', 'mkdir randomStuff' or any other variety of what you want-- what you create is up to you, but keep it organized to make it easier to comprehend.

ls - This allows you to list contents of a directory, whereas ls -l can be used to create a long listing of files AND directories.

man - Use this to show the manual page of a command, such as 'man hier', which shows what each directory is used for.

sudo - Use this command to elevate your privileges (only slightly), but it will only work if the named user has been set as an administrator. It will execute a single command as a privileged user before dropping back down to normal permissions. Sudo -i will allow you to have elevated powers for an extended amount of time-- necessary if you have a lot to do that requires a root user.

su - This command, on the other hand, allows you to switch users. In most cases, this would be used by any ol' user, but it can be useful for the root user.

ssh - This command allows you to access the shell, and you will be able to use most (if not all) the command listed above thus far.

## Linux and File Permissions

* **DISCLAIMER**: You want to do Part 1 using elevated privileges (root) using sudo -i. If you don't, problems could arise from your mistakes.

* The name of the game is changing file permissions for users, groups and others, while adding those users and groups in the process.

*The first thing to note is how both users and groups are created. Users are created by using the command 'useradd [username]', such as 'useradd jim' or 'useradd carl'. To set a password for the aforementioned user, use passwd [username_you_created]-- make sure that you make note of it, or write it down. While it can be reset by the root user-- it is not a habit you want to get into, and it is rather tedious throughout the process.

* Once you add users, you [may or may not] need groups to accompany them. To create groups, use groupadd [name], and refer to such examples as groupadd accounting, management and/or marketing. Once completed, use the usermod -aG command to populate users to a given group. If you wanted to add a user named 'carl' into the group 'management', you would type in usermod -aG management carl-- this is the correct syntax, you don't want to mix them up. From there, you could use id carl to make sure that they are in the group.
* Once you have populated the group, as root, add a file using 'echo /management/something.txt'-- to make sure this file exists, you can use ls -l /management. Make note of the permission triad. In my experience, my end result is -rw-r-----. This means that a user (rather, owner) can read and write, but not execute, whereas the second r shows that the group can look at the file (using cat /management/something.txt), but not write or execute. The last 3 are blank, but it does denote the 'others', which is anyone who is not a) The owner, or b) A member of that group.

### Discussing the RWX Permission Triad (Briefly) & How to change those permissions
* As previously mentioned, r refers to reading, w refers to writing, and x refers to execution. If a file reads -rwxrwxrwx, this would indicate that the owner, user, and 'others' can read, write AND execute, and in regards to any other iteration, such as -rwxr-x--- or -rwx------, it would be pretty self-explanatory.
* The primary thing you should use is chmod u, g or o to either give or remove permissions while using the root user. chmod u+rwx would give the owner the ability to read, write and execute, whereas the opposite would be true if there was a minus (-). On the other hand, chmod o-rwx (as the root user) would remove all of those abilities for 'others'. Lastly, if you want to make sure that you give certain users certain accessibility, but not the group-- use the command chown [user] /directory/file.txt to give that user the properties that an owner would have.
* If you want to make sure only certain people can access the files, either to read, write, or execute, use echo to test writability and cat to test readability-- check it amongst users and make sure you have not enabled root for this to work.


# Other stuff (DHCP)

* Commands to remember:
firewall-cmd --list-all, firewall-cmd --add-service=service --permanent (once done here, use firewall-cmd --reload, and then the --list-all command to check the services.)
systemctl enable dhcpd
sudo - raises our privileges because /var/log/messages is owned by the root user.
cat - writes the file /var/log/messages to the screen
| - sends the output of the previous command to the next command
grep wks01-yourname - filters input for the string wks01-yourname.









