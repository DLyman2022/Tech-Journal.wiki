* 3/2/2020: Lab05: Automation with Ansible-- Quick rundown for understanding. This lab is an extension of the Automation that took place in System Administration 1 (SYS255), which extends upon the previous topics to include both advanced topics and Windows in the process. As a result, we should be able to control our server environments using Ansible on our Ubuntu systems.

* Disclaimer: Every word highlighted in blue will link to configuration files that made these playbooks successful. 
### Condolences and Grievances
* This lab is going to bring about many changes to the environment that we have all (hopefully) come to love. We will be saying farewell to web01, nmon01, Centos 8 (test), and docker01-- much to the chagrin of those who have fallen in love with them, but much to the celebration of those who despised some (if not all) of the boxes. 
* Older boxes, such as ad01, wks01, mgmt01, and fw01, will still continue to be up and running.

## New Beginnings: Setting up Shop
* Since we are dealing with new machines, the need for new addresses, users, passwords and DNS records is upon us. The format for the addresses, as they have been all year, is 10.0.5.x. The new 'controller' system is .90, ansible1 is .91, and ansible2 is .92, which means the addresses are as follows: 
- Controller (Ubuntu) ==> 10.0.5.90 
- Ansible1 (CentOS) ==> 10.0.5.91
- Ansible2 (CentOS) ==> 10.0.5.92
- You should be able to accomplish this through nmtui, and if you haven't already changed the WAN interface to the LAN interface on the three boxes-- do so before you test connectivity. 
* If the system lacks a sudo user, or a user in general named **deployer**, you can use useradd deployer (recommended for CentOS but not Ubuntu), and/or adduser deployer (recommended for Controller or other Ubuntu-like systems). To create/change the password for the user deployer, the correct syntax (for either system) is **passwd deployer**-- you should make the password the same for all three systems.
* You may also find it useful to create a named sudo user bearing the first initial.lastname (MStafford, RWestman, LFitzhughes, etc) format. When adding them to the groups mentioned below, replace <deployer> with your first initial and your last name-- I would still recommend adding deployer (if not strongly encourage) to the wheel/sudo groups. 
* To add these users to sudo/wheel groups-- sudo is the sudo group for Ubuntu, wheel is the sudo group for CentOS-- use the command 'usermod -aG wheel <user>' or 'usermod -aG sudo <user>'. 
* On the mgmt01 system, remove the DNS records for web01, nmon01, centos8 and docker01 if they exist on the system, and add the three new systems. You should make sure that not only the host is being created in this instance, but that the PTR (pointer) record is being created alongside the A (host) record. The addresses should match the ones given above. 

### Testing Phase (Checkpoint #1) 
* To make sure things are up and running (initially), run a couple of commands using PuTTY (or ssh through PowerShell). The first command should be **nslookup controller-<yourname> ad01-<yourname>**, and the commands that follow should be **ping -c1 ansible1-yourname**, **ping -c1 ansible2-yourname** and **ping -c1 champlain.edu**. Assuming everything goes right-- congratulations on the basic connectivity! If not, troubleshoot the issues and practice, practice, practice!
* Another test that should be conducted involves using the named sudo user (such as mentioned above) to switch to the user deployer. The command in question is (from the named sudo user) **sudo su - deployer**, which will prompt a password. From there, the user (deployer) should run sudo -i, which should prompt them for a password for deployer to elevate them to the root user. 

## Installing Ansible 
* The following steps are easy command-line prompts that will help install ansible and other subsequent items (dependencies, repositories, et cetera). 
* The commands (as follows):
- sudo apt-add-repository ppa:ansible/ansible
- sudo apt-get update
- sudo apt-get install sshpass ansible -y
- sudo apt-get install python-pip python-setuptools -y
- sudo pip install wheel pywinrm pywinrm[kerberos]
* When everything above has finally been installed and configured, run **ansible --version** to check the version of Ansible you're running on. 

## Ansible Aftermath
* At this point, you should have already created sudo users named 'deployer' for both the ansible1 and ansible2 systems-- if this is untrue, take the time to create them. The next step is allowing them to elevate to root without the need for a password. 
* This can be done a number of ways, but the way I have come to perform this action (at least for now) is by going to the /etc/sudoers file, finding the wheel/sudo group, and make sure that you uncomment the section that allows passwordless elevation, which should be *Same thing but with wheel* in the contents of the file. You can also script the addition to /etc/sudoers.d by adding: 
- deployer          ALL=(ALL)        NOPASSWD: ALL (Space things equally between the words) 
* On the controller system, create an RSA key pair as the user 'deployer', (this can be done through the command **ssh-keygen -t rsa -C "<name>"** ), and make sure the passphrase is recorded for later use. When the key has been created, use ssh-copy-id <name> to add the key to the deployer accounts on both ansible1 and 2. 
* Following this action, run eval **$(ssh-agent)**, **ssh-add -t <number-of-seconds, example of 14400>**, and then enter the passphrase you set previously on both ansible1 and 2, and then try to ssh using the format of deployer@ansible1 or ansible2-yourname. You should not be met with a password requirement as a result.
* Moving forward, given that both ansible1 and 2 should resolve via DNS, go to the deployer on the 'controller' system, and run a few commands:
- pwd (Should be met with /home/deployer)
- mkdir -p ansible/roles
- cd ansible/ (To get into the directory, changing from ~ to ~/ansible$)
- nano inventory.txt (or w/e you like... but create the file either way)
- cat inventory.txt (Should show contents of file, which should just contain ansible1-yourname and ansible2-yourname)
- While also in the ansible directory, run **ansible all -m ping -i inventory.txt** to confirm basic connectivity, and then additional commands (such as **ansible all -a id -i inventory.txt**). 

## Webmin and Playbook execution
* The first thing you want to do is go back to the inventory.txt file, and add [webmin] above ansible2, so that our hosts can be categorized by type. Run **ansible webmin -m ping -i inventory.txt** to ping JUST the [webmin] hosts. You may use **cat** to look at the file before running the command, just to make sure the tag has been applied successfully. If successful, only ansible2 will have been pinged. 
* Following this, run **ansible-galaxy install semuadmin.webmin -p roles/**, which will install the webmin role. When you run the command **ls roles/**, you will find (if installed correctly) semuadmin.webmin.
* Afterwards, create a playbook named webmin.yml within the roles directory (/roles/), which should read like: 
* ( '-' will indicate a space (when indented), not including the ---, - name, and - semuadmin.webmin)
* ---
- -name: webmin SYS265
- hosts: webmin
- become: true
- vars:
- --install_utilities: true
- --firewalld_enable: true
- roles: 
- - semuadmin.webmin

* Afterwards, run **ansible-playbook -i inventory.txt roles/webmin.yml**-- this executes the playbook. After that, go to ansible2-yourname.yourname.local:10000 to access the web client, and log in using credentials assigned to root, such as the username 'root' and the password you have assigned for that user. If successful, you should have access to the user interface. 

## Deploying your OWN role
* If you go to [Ansible Galaxy](https://galaxy.ansible.com/), you may search for numerous roles that you can deploy. For the sake of time, I did Nginx from this [role](https://galaxy.ansible.com/geerlingguy/nginx), and I used both the example playbook from the role, whilst adding a couple of other lines to ensure that I could access the site by hostname and IP.
* Some lines to consider include adding the *become: true* line to the original playbook, and mostly everything from [here](https://serverfault.com/questions/946089/how-to-configure-nginx-access-from-web-browser-using-ansible-playbook) so that accessing the site by hostname and IP is possible. I didn't add **name: Ansible copy file to remote server**, or anything up to 'force', but I did add lines (also addressed in the previous link) that addressed allowing the services through the firewall while automating firewall-cmd --reload with the final line (Bounce firewalld). 
* Now, to execute the playbook, run the command **ansible-playbook -i inventory.txt roles/nginx.yml** (assuming that you named the file nginx.yml), and enter your passphrase to execute all of the tasks.
* Assuming everything was executed correctly, go to http://IP_Address_of_ansible1 or http://ansible1-yourname.yourname.local to access your NGiNX system.

## Preparing MGMT01 for Ansible
* For this portion, you will want to use Powershell from an elevated position (Run as Administrator), and then use **cd ~** to go to the -adm user (PS C:\Users\your.name-adm>). From there, run the following commands:
- wget https://raw.githubusercontent.com/ansible/ansible/devel/examples/scripts/ConfigureRemotingForAnsible.ps1 -outfile ansible.ps1
- ls .\ansible.ps1
- Unblock-File .\ansible.ps1
- .\ansible.ps1 -Verbose ( This will run through and make sure the machine is already prepared for ansible-- if you are waiting more than three minutes, restart your machine and then run that same command again to go through each 'step' that the script is meant to go over )
* Update the inventory.txt file, and add the [windows] group below ansible2-yourname. Below [windows], you will enter mgmt01-yourname, and below that, [windows:vars]. Under the [windows:vars], add the following: 
- ansible_user=your.name-adm@yourname.local
- ansible_connection=winrm
- ansible_winrm_server_cert_validation=ignore
- ansible_winrm_transport=ntlm
- ansible_winrm_port=5986
* Following this, run **ansible windows -i inventory.txt -m win_ping --ask-pass** to ping mgmt01-yourname.
* The playbook, which should be under roles/windows_software.yml, should identify a host (hosts: windows), have a name, should run some tasks, such as win_chocolatey:, which should install firefox and 7zip. It may be preconfigured, but if it isn't, it will function a LOT like the one used to deploy nginx-- albeit not as lengthy.
As follows:
- ---
- -name: install windows applications
- hosts: windows
- tasks:
- --- name: Install Firefox and 7zip
- --- win_chocolatey:
- ------name:
- ----- - firefox
- ----- - 7zip
- ------state: present
* Run the playbook by using ansible-playbook -i inventory.txt roles/windows_software.yml --ask-pass, and adjust the state from 'present' to 'absent' once completed. Run the playbook again, and notice the packages have gone away as a result.  
* Another task is to install Notepad++, but how to do it is rather straightforward. Using the same playbook above, remove firefox and 7zip, and replace it with notepadplusplus. Make sure the state has gone from absent to present, and once the changes have been made, run the playbook once more. 
* Once you have run the playbook, you can run the following into Powershell to show Chocolatey (including the file, core extension), 7zip.install, and the notepadpluss.install/notepadplus 7.8.4. (**C:\ProgramData\chocolatey\bin/choco.exe list --local-only**)
* Congratulations! You've reached the end, and you can now be an 'Ansible Expert'-- at least until we move on from Ansible related content.  


