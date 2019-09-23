*9/23/2019: Assignment 4.1: In this assignment/lab, we will disable root user access through SSH to dhcp01 using PuTTy

# How to do it
* The first thing you want to do is make sure you have PuTTy opened up, otherwise this would be entirely pointless.
* Once you've done this, you will want to log in to root (sudo or sudo -i), and look for the /etc/ssh/sshd_config file using a text editor. In my case, I used nano because it is what I have been the most comfortable with thus far. From there, you will see a variety of text-- you will have to traverse the beginning of this document, but the line you are looking for isn't too far from the top of the screen.
* Scroll down until you find #PermitRootLogin. By default, it will already say yes... however, we must notice that the pound/hashtag (#) in front of PermitRootLogin makes it a comment. This cannot go into effect until we remove the pound/hashtag, because if something is commented out, it doesn't get executed. 
* To 'execute', or to at least put it into effect-- remove the (#) and change the 'PermitRootLogin' from 'yes' to 'no'. By doing this, it will not allow root user access. Make sure you also do a service restart by doing 'systemctl sshd restart'.
* If successful, use cat /var/log/secure | grep "not met" to check the logs (using PuTTy), and as long as it reads sy

# What logic is used to prevent this login?