* 3/2/2020: Lab05: Automation with Ansible-- Quick rundown for understanding. This lab is an extension of the Automation that took place in System Administration 1 (SYS255), which extends upon the previous topics to include both advanced topics and Windows in the process. As a result, we should be able to control our server environments using Ansible on our Ubuntu systems.

### Condolences and Grievances
* This lab is going to bring about many changes to the environment that we have all (hopefully) come to love. We will be saying farewell to web01, nmon01, Centos 8 (test), and docker01-- much to the chagrin of those who have fallen in love with them, but much to the celebration of those who despised some (if not all) of the boxes. 
* Older boxes, such as ad01, wks01, mgmt01, and fw01, will still continue to be up and running.

## New Beginnings: Setting up Shop
* Since we are dealing with new machines, the need for new addresses, users, passwords and DNS records is upon us. The format for the addresses, as they have been all year, is 10.0.5.x. The new 'controller' system is .90, ansible1 is .91, and ansible2 is .92, which means the addresses are as follows: 
- Controller (Ubuntu) ==> 10.0.5.90 
- Ansible1 (CentOS) ==> 10.0.5.91
- Ansible2 (CentOS) ==> 10.0.5.92
* If the system lacks a sudo user, or a user in general named **deployer**, you can use useradd deployer (recommended for CentOS but not Ubuntu), and/or adduser deployer (recommended for Controller or other Ubuntu-like systems). To create/change the password for the user deployer, the correct syntax (for either system) is **passwd deployer**-- you should make the password the same for all three systems.
* To add these users to sudo/wheel groups-- sudo is the sudo group for Ubuntu, wheel is the sudo group for CentOS-- use the command 'usermod -aG wheel <user>' or 'usermod -aG sudo <user>'. 
* On the mgmt01 system, remove the DNS records for web01, nmon01, centos8 and docker01 if they exist on the system, and add the three new systems. You should make sure that not only the host is being created in this instance, but that the PTR (pointer) record is being created alongside the A (host) record. The addresses should match the ones given above. 