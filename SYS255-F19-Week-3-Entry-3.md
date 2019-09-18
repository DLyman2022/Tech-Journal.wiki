* 9/17/19: "Lab" 3.2: This was more of an educational 'lab', meant to help us experience Linux and our DHCP01 system. This, however, will not be going over the assignment itself... instead, we will be looking at important terms, facts, and commands.

# Understanding Linux Directories ( 5 Most Common )
* **The root, or '/' directory** - This is much like the C:\ drive/directory for Windows, minus the lettering system. You will likely find everything on your Linux system here (if you don't... call for help), and it is indisputably the most common of all the directories. 
* **The boot, /boot directory** - You will find all files that are necessary to boot the system up, such as the GRUB boot loader files or Linux kernels. You will not, however, find any config files for that boot loader here. Those files reside in the /etc directory.
* **The /etc (configuration files) directory** - As previously mentioned, the /etc will have those pesky boot loader config files you will looking for. These files can be edited through a text-editor (vim, vi, or nano), and it should be noted that these config files are **SYSTEM-WIDE**, you can find the user-specific variants in the /home directory.
* **The /home directory** - Oh look! More referencing! Most things, specifically anything user specific, will be found here. In addition, user specific data files should be found here, and that user will only have write access until they are a root user.
* **The /media directory** - This directory will contain any sub directory in accordance to the insertable media inserted. This could be a thumb drive/flashdrive, CD or any other insertable media. The user can access the contents of this media if it is inserted. 

# Some more Linux commands..."How To's"
* In a previous entry, many commands were listed. This time around, we will look at more commands and how they are used.
* The first command we will look at is the **cp**, or 'copy command'. This can copy files and directories, but in a specific manner (An example is 'cp [object in question, which is /etc/hosts, and [Destination]']. Another prime example is cp /etc/hosts --> /home/your_name/sys255/assignments, which will copy the 'first' to the 'second'. 
* If you want to check this, use the 'tree' command-- if successful, you will find the hosts file under the assignment directory.
* The next two commands are for text editors. The first involves **nano**, which is done by using nano /home/ and then whatever directory the file is located in. The second is **vi/vim**, which is done by doing a quite similar tactic of vi or vim /home/somename/etc.
* If you want to add a user account, AND set a password for that user account, use the useradd and passwd user_of_choice commands. Useradd, as it might imply, can add a user given that you give them a name (thickmint). Doing so will create the user 'thickmint', but if you want to set a password for them, do passwd thickmint, which will then allow you to create a password for that account.

* Lastly, we are going to cover the commands that help us gain information on a specific command AND on users that would be currently logged into the computer at a given time.
* The undisputed king, in my book, involving the discovery of more information regarding certain commands is 'info'. How it works is using 'info' and some other command, such as 'info vim', 'info tree', 'info nano', or 'info pwd'. It is an extremely useful command if you want to learn more about other commands. 
* There are a wide variety of commands that could tell you who you are logged in as, such as 'who', 'whoami', or 'hostname'-- they all give you pertinent information. However, if you wanted more information, you should use 'w' to find out who is logged in, what they are doing and when they last logged in.

