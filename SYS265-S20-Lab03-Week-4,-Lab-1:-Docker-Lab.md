* 2/11/2020: Lab03, Docker Lab: Quick rundown for understanding: In this lab, we will be focusing sternly on Ubuntu rather than Cent-OS. We will be working with a new box, named docker01-yourname, which itself is running on Ubuntu-18.04 (Ubuntu, Version 18.04). It will also be running Docker (which we will go into greater detail with eventually), and you will learn to love (or hate) docker in the long run. 

## Getting Familiar w/ docker01
* There are some prerequisites that need to be addressed, such as changing the WAN to LAN, the address to 10.0.5.12 (DHCP is running on docker01), the gateway to 10.0.5.2 and DNS to 10.0.5.5, AND the hostname to docker01-<yourname>. 
* Additional things that should be 'executed' involve adding both PTR and A records to the DNS (on mgmt01) for docker01, creating a named sudo user and disabling remote SSH. However, you will need to note that this is NOT CentOS, and therefore, the same normalities we are used to, such as useradd name or usermod -aG wheel username, do not apply in the same way. 
* In fact, wheel is not the group you would add the user to, nor is useradd even remotely correct. I will speak more on this once the first portion is out of the way-- such as how to access the files containing the hosts and IP addresses. 

## Huh? What's going on?
* You might be wondering on how you're going to set a static IP address through our new Ubuntu-oriented docker01? nmtui and/or doing it the ol' fashioned sysconfig/network-scripts way isn't going to cut it this time. Our systems are not preconfigured to have nmtui, so instead, we have to use the text editor of our choice, and navigate to the /etc/netplan directory. 
* You can either cd /etc/netplan and then access the file, or you can <text.editor> /etc/netplan/50-cloud-init.yaml. From there, you are going to have to add a couple of things VERY carefully. As I have come to find out, it turns out that Ubuntu (and most of these files within our docker01 system) _**absolutely hate**_ the usage of tabbing instead of just using spaces.
* What you want to add (if not present in the file), is the addresses section, gateway4 section, and the nameservers section. (Note: ==> denotes a new line) The syntax would look like this: addresses: [10.0.5.12/24] ==> gateway4: 10.0.5.2 ==> dhcp4: (change from true to false) ==> nameservers: ==> addresses: [10.0.5.5] ==> search: [yourname.local]. 
* One thing to note is that any and every file needs to be spaced correctly and consistently. The addresses portion would have to spaced to be separate from the interface (in our case, make sure the 'a' in addresses starts at the '1' of ens160). This is also true for both the nameserver iteration of the addresses: and search:, where the 'a' and 's' should start at the 'ers' part of the nameservers. Lastly, if it isn't already present, make sure version: 2 is the last line, while it lines up with the 'ethernets:' line. 
* If you mess up during the entire encounter-- no worries. Run the command ***sudo netplan --debug apply***. That way, if something wasn't configured correctly, it will debug the file and tell you if something went wrong. If it mentions something isn't right, you will have to configure it until the wrongs have been righted. However, if it returns no issues, let the command run until it shows that it is done, and run ip addr to make sure the IP has been set.

## Updating Hostname & Hosts file
* Updating the hostname is relatively simple: run the command 'hostnamectl set-hostname hostname-you-want'-- you can alternatively also run 'sudo hostnamectl set-hostname <hostname>'. There are a couple more steps before the process is complete. 
* Firstly, go to the /etc/hosts file, and change the old hostname to the new one, but do not remove the 127.0.0.1/127.0.1.1. You will want to do (on a new line) ==> 10.0.5.12 <hostname>. Afterwards, go to the /etc/cloud/cloud.cfg file, and if preserve_hostname: is set to false, change it to true. If everything went correctly in both files, use the hostnamectl file to verify this. If you don't see the hostname you put in-- troubleshoot, but if you do, congratulations!

## Last of the Prerequisities
* Great! You have networked everything, and you now have A and PTR records added to your DNS on mgmt01. However, the end isn't here yet-- two more steps must be taken before the procedures in this lab can take place. Firstly, we still need to add the user correctly and disable remote SSH. 
* To add the user, as we did mention early in, useradd is a lower-level utility on Ubuntu than it was on CentOS. While yes, it still adds the user on the system, it doesn't create a home directory (/home/yourname) and this is a problem later on. Coming from personal experience, this was a pain to fix, because you have to delete the user, and if you created a home directory to mimic the /home/yourname directory, you must delete that and go back to square one. 
* The command you actually want to use is **adduser name**, and in some cases **sudo adduser name**. On CentOS, we were able to add users to the 'wheel' group so that they could run as a 'sudo' user, but on Ubuntu, you would want to use usermod -aG sudo <username> instead of wheel, as sudo is the 'wheel' of Ubuntu. 
* The final thing to do is go to the /etc/ssh/sshd_config file, until you come about #PermitRootLogin. If the '#' is present, remove it to uncomment it, and if has 'yes', change it to 'no'-- once done, it should look like PermitRootLogin no. Once the file has been exited, you should be able to run either **sudo systemctl restart sshd** or just **systemctl restart sshd** to restart and apply the changes. 
* In the end, you should now have a properly configured network on a LAN interface, with the IP of 10.0.5.12, subnet mask of /24 (255.255.255.0), DNS of 10.0.5.5 with a search domain of yourname.local, a *named* sudo user, properly configured sshd_config, 50-cloud-init.yaml and hosts file and a newly configured hostname (docker01-yourname).

### Testing SSH Connection
* This portion of the lab is very straight forward: use PuTTY or PowerShell SSH from the mgmt01 server, and connect through the hostname. You will be prompted with a login prompt, and if you choose root and enter the password for root, you will be denied. However, if you login as the named user you created, you will be able to sudo -i into root. 

# Installing Docker 
* Note: These instructions are for Ubuntu 18.04-- If you are running CentOS 7, you may go [here](https://www.digitalocean.com/community/tutorials/how-to-install-and-use-docker-on-centos-7).
* In this portion, we will focus solely on installing Docker on our system. There are numerous steps that must be followed for this to happen but in the long run, everything should work out. 
* Firstly, you will want to run **sudo apt update**, and then **sudo apt install apt-transport-https ca-certificates curl software-properties-common** to install the prerequisite packages that allow apt to use packages over the HTTPS protocol. 
* Following this, we must run a command to add the GPG key for the official Docker repository to our system. The command in question is **curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -**
* To add the Docker repository to APT sources: **sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu bionic stable"** and then **sudo apt update** once the repository has been installed. 
* To ensure that you will be installing from the Docker repo rather than the default Ubuntu one, run **apt-cache policy docker-ce**, and you should get an output for docker-ce, which at this point shouldn't be installed, but at least the candidate for installation (Ubuntu 18.04(bionic)) should be present. Now, to officially install Docker, you will want to run the command **sudo apt install docker-ce**, and **sudo systemctl status docker** to ensure it is running. If it's inactive, run the command **sudo systemctl enable docker** and **sudo systemctl start docker** to (1) Enable the Docker process to start on boot, and (2) start Docker (if it isn't already running). At this point, docker should be mostly operational. 

### Executing Docker Commands w/o Sudo
* If you try to run this as a named user, rather than a root user, you will be unable to run the command properly. To fix this, and you want to avoid typing sudo all the time, use the command we used to add the user to the sudo group-- namely, the **sudo usermod -aG <group> <user>**, in which the group will be 'docker', and the user will be whatever you named your user. To apply the changes, you can either log out of the server or do **su - <user>**, and then **id -nG**-- which should output <user> sudo docker 

### Using the Docker Command 
* The syntax for running the docker command is as follows: docker [option] [command] [arguments]. If you would like to view all the available subcommands, type **docker**, and if you wish to view the options available for that subcommand, run **docker <subcommand> --help** or **docker info** for system-wide information about Docker. 
* The subcommands are as follows: 
* attach - Attach local standard input, output, and error streams to a running container
* build - Build an image from a Dockerfile
* commit - Create a new image from a container's changes
* cp - Copy files/folders between a container and the local filesystem
* create - Create a new container
* diff - Inspect changes to files or directories on a container's filesystem
* events - Get real time events from the server
* exec - Run a command in a running container
* export - Export a container's filesystem as a tar archive
* history - Show the history of an image
* images - List images
* import - Import the contents from a tarball to create a filesystem image
* info - Display system-wide information
* inspect - Return low-level information on Docker objects
* kill - Kill one or more running containers
* load - Load an image from a tar archive or STDIN
* login - Log in to a Docker registry
* logout - Log out from a Docker registry
* logs - Fetch the logs of a container
* pause - Pause all processes within one or more containers
* port - List port mappings or a specific mapping for the container
* ps - List containers
* pull - Pull an image or a repository from a registry
* push - Push an image or a repository to a registry
* rename - Rename a container
* restart - Restart one or more containers
* rm - Remove one or more containers
* rmi - Remove one or more images
* run - Run a command in a new container
* save - Save one or more images to a tar archive (streamed to STDOUT by default)
* search - Search the Docker Hub for images
* start - Start one or more stopped containers
* stats - Display a live stream of container(s) resource usage statistics
* stop - Stop one or more running containers
* tag - Create a tag TARGET_IMAGE that refers to SOURCE_IMAGE
* top - Display the running processes of a container
* unpause - Unpause all processes within one or more containers
* update - Update configuration of one or more containers
* version - Show the Docker version information
* wait - Block until one or more containers stop, then print their exit codes
* If you want to test out your sudo user access, just type out **docker version**, which should show that you have at least basic access.

## Docker Commands/More Docker
* Quick usage of commands for our Docker system include running hello-world through Docker. To do this, use **docker run hello-world**, which should print Hello from Docker! among many other lines of text (until we get back to our empty line).

* Earlier, we installed docker-ce-- this time, we want to do **sudo apt install docker-compose** (you should be able to run it without sudo, as long as you're in root-- but if you aren't, that should work)
* Run docker-compose version to verify that it has been installed, and run docker images to list the downloaded images that exist on docker01. You may also find it useful to run cat /etc/lsb-release to view the current version of Ubuntu on docker01, echo "current kernel is:$(uname -a)" to print out the current version of docker01's linux kernel, and docker run -it archlinux /bin/uname -a to both print out the kernel being used by the Ubuntu container while invoking the container of the stored Ubuntu image, in addition to an interactive bash command prompt.
* Later down the road, you will need to allow some ports through one of two ways-- you can install firewalld to get the firewall-cmd commands, or you can run sudo ufw allow <port>-- you can also go a step further and do sudo ufw allow <port/tcp or /udp>. In our case, we would want to type in either **firewall-cmd --add-port=32768/tcp --permanent** or **sudo ufw allow 32768/tcp**, and then go to **http://docker01-yourname:32768**. We should run into the test app (which you can setup by running **docker run -d -P training/webapp pytohn app.py** and then **docker ps** to make sure that container is running).
* If that wasn't your case, however, keep trying and troubleshoot! Once everything has worked according to plan, check for the name of the python 'testapp' and use **docker stop <whatevernameispresentthere>**

## Last Step! Dockerizing Wordpress!
* This is actually quite simple to start. First and foremost, you want to make sure you create an empty project directory-- which in his case should be made by **mkdir wordpress**. You will then **cd wordpress** to go to that directory, and then you will use the text editor of your choice (vi, vim, nano, et cetera) to create a docker-compose.yml file. You will want to make sure the configuration and spacings are identical to what is presented on step 3 from [this site](https://docs.docker.com/compose/wordpress/). 
* You will then run **docker-compose up -d** from the WordPress directory, and by then, you should be able to access your docker01 site from port 8000. The correct address would look something like this: **http://docker01-yourname:8000/**. You will have to set up WordPress from here, but it shouldn't take more than five minutes to implement!

### Things to Learn:
* (1) [[WordPress]]
* (2) [[Docker]]
* (3) [[Adduser]]

