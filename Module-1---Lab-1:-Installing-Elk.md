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
* After this, you can add the repository definitions for either one that contains only features that have been licensed under Apache 2.0 (OSS Elasticsearch), or just a general repository definition for Elasticsearch
``` 
(FOR OSS Elasticsearch)
echo "deb https://artifacts.elastic.co/packages/oss-7.x/apt stable main" | sudo tee -a /etc/apt/sources.list.d/elastic-7.x.list
```
```
(FOR BASIC REPO DEFINITION)
echo "deb https://artifacts.elastic.co/packages/7.x/apt stable main" | sudo tee -a /etc/apt/sources.list.d/elastic-7.x.list
```
* Following this, you will run **sudo apt-get update** and **sudo apt-get install elasticsearch** to update your repositories first and then install Elasticsearch afterwards.
### Creating/Editing elasticsearch.yml
* This config file consists of general settings (such as node names), network settings (hosts and ports just to name a few) and where we should find data that has been stored, or where there is memory, log files, et cetera. We're dealing with a local VM through VCenter, so we want to make sure it is bonded to a Private IP or just localhost. I personally used the Private IP option.
* Below, coupled with the command to use to edit the file, is what you should add to the file.
```
(This is the file to travel to)
sudo vim /etc/elasticsearch/elasticsearch.yml

# You will have to update these portions, either by uncommenting, updating, or adding to the Network section or subsequent sections where the options may/may not be.
network.host: "<PrivateIP>" (Use the IP assigned to your box)
http.port:9200
cluster.initial_master_nodes: ["<PrivateIP>"]


```