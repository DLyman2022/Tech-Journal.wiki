* Step 1: Refer to [this](https://github.com/DLyman2022/Tech-Journal/wiki/SYS255-F19-Week-5-Entry-1:-Assessment-Gameplan) for similar tactics used for reconfiguring our entire system.

Refer to this for any additional steps:
[https://www.liquidweb.com/kb/how-to-install-wordpress-on-centos-7/](https://www.liquidweb.com/kb/how-to-install-wordpress-on-centos-7/)

## Section for Commands
* Add a user (adduser (name))
- Set password ==> passwd name
* Create sudo user ==> usermod -aG wheel (name)
* Secure SSH by going to /etc/ssh/sshd_config using the text editor of your choice, and then prevent root logins, where you will change PermitRootLogin yes to PermitRootLogin no
* Follow that up with a service sshd restart-- use the su - name command from this point forward. If service doesn't work, use systemctl sshd restart. 


### Goals for this Assessment
1. Create a sudo user
2. Be able to secure SSH
3. Join a linux server to a domain
4. Adjust the DNS
5. Be able to install a blog AND an HTTP server
6. Be able to adjust our local CentOs firewall (firewall-cmd) to allow blog traffic in.
7. Practice (prior to assessment) installing blogging or content management software on web01. 
8. Demonstrate a working blog.

### So... what now?
* First, let's consider a couple of things we need to install first...
1) Make sure that you install the MariaDB Server (Easy command to use: **yum install mariadb-server**)
2) Make sure you use systemctl to enable and start mariadb (Commands to use: systemctl enable mariadb, systemctl start mariadb)
3) mysql_secure_installation is something you can do.
4) If the mysql command doesn't work, use mysql -u root -p
5) While using mysql, enter in the following:
* CREATE DATABASE wordpress;
* CREATE USER adminuser@localhost IDENTIFIED BY 'password';
* GRANT ALL PRVILEGES ON [whatever your database is called].* TO [whatever your admin user is called]@localhost IDENTIFIED BY '[whatever you set the password to be]'; ( Please remember all of these-- they will be vital later...)
* Lastly, FLUSH PRIVILEGES; to issue the changes
After this, you can exit MYSQL by entering in: exit

### Installing WordPress
* First, cd ~ to go to the home directory
* wget http://wordpress.org/latest.tar.gz
* IF you don't have wget on your system, use **yum install wget**
* Unzip the file using **tar -xzvf latest.tar.gz**
* To move that file to the public_html (aka, /var/www/html/), use sudo rsync -avP ~/wordpress/ /var/www/html/
* Just so wordpress has the ability to upload files, we should create the uploads directory-- so we can use **mkdir /var/www/html/wp-content/uploads
* Afterwords, we should use **sudo chown -R apache:apache /var/www/html/* 

## Configuring WordPress 
* First, go to where the wp-config.php is installed, and where WordPress is installed-- by using cd /var/www/html
* Copy the file by entering in: **cp wp-config-sample.php wp-config.php**
* To make necessary changes, use a text editor of your choice (vim, or in my case, nano): nano wp-config.php

## IF PHP ISN'T UP TO DATE
* Check PHP version using: php --version
* wget -q http://rpms.remirepo.net/enterpreise/remi-release-7.rpm
* wget -q https://dl.fedoraproject.org/pub/epel/epel-release-latest-7.noarch.rpm
* To install either file, once they have been 'got':
* yum install https://dl.fedoraproject.org/pub/epel/epel-release-latest-7.noarch.rpm
* yum install http://rpms.remirepo.net/enterpreise/remi-release-7.rpm

Additional steps:
# rpm -i remi-release-7.rpm epel-release-latest-7.noarch.rpm
FOR PHP 7.0 EXECUTE:
# yum-config-manager --enable remi-php70
FOR PHP 7.1 EXECUTE:
# yum-config-manager --enable remi-php71
FOR PHP 7.2 EXECUTE:
# yum-config-manager --enable remi-php72

# yum install php

# Additional Steps for Apache Installation, Firewall-cmd Config 
* Set IP address to whatever we are meant to
* Default gateway should be 10.0.5.2 (Firewall address)
* DNS should be 10.0.5.6
* Domain should be yourname.local (gary.local, as an example)
* If using nmtui, type that in and go to 'Edit Connection'
* If nmtui isn't working too well, use the config file method-- in which you can use the text editor of your choice. 
* To do this, enter something such as nano /etc/sysconfig/network-scripts/ifcfg-ens192... the interface name may differ depending on your system. 
* Make sure you set BOOTPROTO=none, if already set to BOOTPROTO=dhcp, and enter any pertinent information
* The command systemctl restart network should apply these settings.
* Install httpd package by doing yum install httpd-- do this as root, or you could have trouble. 

# Firewall-cmd Config
* Checking what is there ==> firewall-cmd --list-all (Should be done as root)
* Adding ports (80, 443) ==> firewall-cmd --add-port=80/tcp --permanent, firewall-cmd --add-port=443/tcp --permanent
* Adding services (http, https) ==> firewall-cmd --add-service=http --permanent, firewall-cmd --add-service=https --permanent.
* In my case, I did both (just to be safe). After you have added these, do firewall-cmd --reload to reload the firewall, and then firewall-cmd --list-all to make sure the changes have been applied. 
* ALSO: systemctl enable httpd, and systemctl start httpd ==> 1) Enables as boot, 2) Started. You may also choose to do systemctl status httpd to make sure everything is working and that there are no errors.

## Linux Domain Join 
* The command to use is sudo yum install realmd samba samba-common oddjob oddjob-mkhomedir sssd. After this, make sure the timezones are consistent-- problems could arise if you don't. 
* After this, do realm join --user=whatever_your_domain_admin_username_is@whatever_domain_name_is.local whatever_domain_name_is.local realm list. If you want to be sure, type in realm list just to be sure. 
* Use an external user (perhaps alice, or bob-- whatever you have made), to verify this through PuTTy or PowerShell. Login as alice@domain-name.local, which will then become alice@domain-name@web01-yourname. 
* Run the commands ** id, pwd, whoami ** to check everything, and back in the Active Directory system, check Active Directory Users and Computers, and travel to the Computers Section, where you should see FS01 and WKS02-- and alternatively blog01 once it has been entered.

## Windows DHCP Server Configuration
* If this is absolutely necessary for the assessment-- this is just a fallback just in case.

* Use PowerShell on the FS01 system, use Install-WindowsFeature DHCP -IncludeManagementTools (Check on ad system if you aren't sure), and follow it up with Add-DhcpServerv4Scope -Name "Internal", which will prompt you with three fields-- -StartRange, -EndRange, 10.0.5.100 and 10.0.5.150 respectively, and the final field will be -SubnetMask [DottedMask], which we will set to 255.255.255.0 (/24)

* Next, we want to set the network settings for DHCP using Set-DHCPServerv4OptionValue -DNSServer [dnsIP=10.0.5.6] -DNSDomain [yourname.local] -Router 10.0.5.2. An example of what a completed command of this caliber would look like: Set-DHCPServerv4OptionValue -DNSServer 10.0.5.6 -DNSDomain jimmy.local -Router 10.0.5.2
* Lastly, we want to use #Get-DHCPServerv4lease -ScopeID IP (should be 10.0.5.150 for WKS02) to view existing (current) leases, and Get-DHCPServerV4Scope to see the Scope ID.
Considering everything was done correctly, there should be no issue.
*Make sure you can check the lease on wks-assessment from the AD system through the DHCP Manager tool-- you may or may not have to add it manually by getting a couple of roles and services. If DHCP Manager isn't showing up, you should add the following: Remote Server Administration Tools (IF not already done), and then the DHCP Server Tools portion from Role Administration Tools.

* After it downloads, make sure you have the correct credentials to finish the configuration processes, and then when you look at either Tools -> DHCP or DHCP, FS01-[yourname] --> Right-click, and then DHCP Manager. If you are able to do this, everything has been installed correctly. Additionally, if you can see the lease for wks-assessment, you should be all set.


