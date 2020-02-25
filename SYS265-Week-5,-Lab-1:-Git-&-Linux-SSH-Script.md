* 2/24/20: Lab04: Git & Linux SSH Script: Quick rundown for understanding: The point of this lab is to add configurations, source files, and scripts (among many things) to our git repository, in an attempt to make it more useful in the long run.

# GIT it going
* If not already done, install git on docker01 (Refer to Docker Lab)
* One of the first things you want to do is clone the repo using **git clone https://github.com/<username>/<name-of-tech-journal-repository>**, which will prompt you for both the username and password. You will want to make a directory structure once you have cloned the repo.
* To do this, you can use the sudo command, and **mkdir -p /<tech-journal-name>/<name-for-SYS265-section>/docker01**. This should create each directory, and you may find it useful to use the cp command to copy files into it (cp file source ==> file destination). (MAKE SURE YOU ARE AT THE DOCKER01 DIRECTORY!)
* Once this is done, try running 'echo "docker01 configuration" >> README.md' to populate the file 'README.md' with "docker01 configuration", and the following commands to add, commit, and push the files.
* git add . will add the file(s) to the docker01 section, git status can be used to check if anything has been modified, added, or changed, git config will be used to configure information, git commit -m "<message>" will commit the file, and git push will push the file into the wiki. 
* Something important to note here is git config-- especially when dealing with new systems. The commands are as follows: **git config user.email <email> and git config user.name (username)**. When running git commit -m, whatever is typed between the set of quotation marks (such as "added a readme") will be displayed. If you go to your <>Code section of the repository, you should find the files you added from docker01 under the ../docker01/ branch.
* If you delete a local file, such as that README file, you can always do 'git checkout .' to restore the deleted file. 

## GIT on Windows
* In this instance, you will go to the mgmt01 system, go to git-scm.com/download/win and download the 64-bit Git, and when the program has been executed, use the same git clone command to clone the repo. If successful, you should be able to use mkdir mgmt01 to create the mgmt01 directory, and then you should be able to cd (change directory) your way to the mgmt01 directory.
* Once that has been done, you can run 'echo hostname >> README.md', and then you can git add, git commit and git push the README.md from mgmt01 to the mgmt01 branch. In the case of the lab, we were meant to echo OUR hostname to README.md, and this can be done one of two ways. If you want to be cheap, you can 'echo mgmt01-yourname >> README.md', but if you want it done correctly, run 'echo $HOSTNAME >> README.md'
## PULL! PULL!
* Doing all of this, however, means that docker01 is out of sync with the online version. To rectify this, do git add ., git status, and git pull. This should update your repository for the changes made (in the files, that is)
# Clone Wars: Cloning Yet Another
* We have already cloned the tech journal before using git clone-- this will be the same set of circumstances. Web01 is most likely lacking git-- we will use yum install git to fix this problem. Once we have cloned the repo, we want to make sure we are up to the SYS265 level. We will run **mkdir -p linux/{public-keys,centos7}** to make the directory **linux** and the files **public-keys** and **centos7**. If you want to verify that the files have been created, run ls from the **linux** directory. 
* From there, create a file using the command **<text.editor> centos7/secure-ssh.sh**, follow it up with **chmod +x centos7/secure-ssh.sh**, and follow that up with **cat centos7/secure-ssh.sh** to display the script. 
* Once done, add, commit and push the file-- and make certain that it is under the centos7 branch.

## Tricky, Indeed!: RSA keypair
(Make sure you are in the linux/public-keys directory)
* To create a keypair (RSA, to be specific), run ssh-keygen -t rsa -C "<user-you-specify>", and once you have entered in your passphrase, run **cp ~/.ssh/id_rsa.pub .** to copy the public key to the local repo-- you do NOT want to forget the .pub, either, as that would send your private key. You will be using the public-keys branch, and you will add, commit, and push your ***public*** key (via web01) to github. 
* Once everything has been done correctly, we will want to 'harden the script'. To do this, we will want to 'git pull' on docker01 to synchronize our repositories. 
* From the tech-journal branch, we will hard code a user that can only login through the RSA Private key-- and for the sake of being original, we are going to name the user sys265.
* The commands to run here are important...:
- sudo useradd -m -d /home/sys265 -s /bin/bash sys265
- sudo mkdir /home/sys265/.ssh
- sudo cp <SYS265 directory>/linux/public-keys/id_rsa.pub /home/sys265/.ssh/authorized_keys
- sudo chmod 700 /home/sys265/.ssh
- sudo chmod 600 /home/sys265/.ssh/authorized_keys
- sudo chown -R sys265:sys265 /home/sys265/.ssh 
* If you run the ssh-keygen command for sys265-- there shall be no issue, but if you did it for your system-- that's totally fine, but you have given yourself a couple of extra steps. If all is well, you should be able to do **ssh sys265@docker01-yourname**-- if it asks you for the password or passphrase, run the following command to allow passwordless logins. The command is: **eval $(ssh-agent -s)**, and the command to add the SSH private key to the ssh-agent (using **ssh-add ~/.ssh/id_rsa**). Once everything has been done correctly, you should be able to SSH without issues. 
* To modify your script to be more than just a place for placeholder text, use the lines (defined by the sudo command) above, but replace sys265 with $1-- this will allow whatever you execute the file as (be it ./secure-ssh.sh fakeuser or batman) to be created. 
* The script that I wrote works just about as well as it should, but it has run into two similar errors time-and-time again, that I am unable to rectify at this time. The passwordless login does not work post-execution, and some crucial parts of the program cannot be found (for some reason or another). 
* If you, however, have everything working, try executing the file (as demonstrated above), using cat to display the script and ssh to connect to the user. You should also send a direct link to the new secure-ssh.sh file from your github to show the change from placeholder to passwordless wonder!
