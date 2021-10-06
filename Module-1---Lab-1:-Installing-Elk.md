### Module 1 - Lab 1: Installing ELK (Elasticsearch) 
## Adding user(s) to Ubuntu-wan 
* First, you will want to run:
```
sudo adduser <yourname>
```
* Oftentimes, most instruct you to answer the prompts when prompted... in this case just hit enter through each one. 
* As a sudo user (champuser), run the following commands:
  - This will give the specified user (yourname) sudo permissions
``` 
sudo usermod -aG sudo <yourname>
```
  - The next will give you the ability to set your hostname
```
sudo hostnamectl set-hostname elk-<yourname>
```
* Log out of the box and log in with your new user-- whatever the name is that you give it. 
* NOTE: Now that you have this new user, don't forget to change the password to something only _you_ would know-- a user could mess with your server if the password is the default password. This can be done by:
``` 
sudo passwd champuser (this could be changed to change the password of the user you created, as well!)
```
### Adding Elasticsearch's signing key
* This is meant to verify the downloaded package for Elasticsearch
```
wget -qO - https://artifacts.elastic.co/GPG-KEY-elasticsearch | sudo apt-key add -
``` 
### Installing additional packag(es)/Repository definition(s) and installing Elasticsearch
* Before installing the package for apt-transport-https, you will want to update your repositories. This can be done by running: **sudo apt-get update** and then following it up by running **sudo apt-get install apt-transport-https**
* After this, you can add the repository definitions for either one that contains only features that have been licensed under Apache 2.0 (OSS Elasticsearch) 