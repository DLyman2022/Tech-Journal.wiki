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
* You can then run/start Elasticsearch by running: **sudo service elasticsearch start**, or through systemctl... **sudo systemctl start elasticsearch** (it may appear as elasticsearch.service for systemctl)
* To test if it is working, traverse to **http://(yourip):9200**
* If correct, and everything is working, based on the output from the assignment, it should look like (or at least similar to...): 
```
{
  "name" : "elk-(yourname)",
  "cluster_name" : "elasticsearch",
  "cluster_uuid" : "bzFHfhcoTAKCH-Niq6_GEA", (Likely to be different for everyone)
  "version" : {
    "number" : "7.1.1", (In our current version, it should be "7.15.0")
    "build_flavor" : "default",
    "build_type" : "deb",
    "build_hash" : "7a013de", (Different on my machine)
    "build_date" : "2019-05-23T14:04:00.380842Z", (Build date should be set, for the most part, to 2021-09-16)
    "build_snapshot" : false,
    "lucene_version" : "8.0.0", (8.9.0 in our distribution)
    "minimum_wire_compatibility_version" : "6.8.0",
    "minimum_index_compatibility_version" : "6.0.0-beta1"
  },
  "tagline" : "You Know, for Search"
}
```
* **PLEASE NOTE THAT THESE WILL BE DIFFERENT FOR EVERYONE-- DON'T WORRY IF THIS DOESN'T LOOK THE SAME!** 
### Installing Logstash/Kibana
### Logstash
* To install logstash-- or at least the setup before installing the _actual_ logstash, you will want to run **sudo apt-get install default-jre**, and run **java -version** to check that it (java) has been installed.
* If it has been installed, it should present you with information surrounding openjdk verison, Runtime environment, and 64-Bit Server VM. 
* To _actually_ install Logstash, however, you would want to then run: **sudo apt-get install logstash**. Don't actually run anything yet-- we will configure stuff for Logstash after Kibana has been installed/started.
### Kibana
* For Kibana, it can be installed by: **sudo apt-get install kibana**. You will have to open up the configuration file (using your choice of text editor, be it **vim**, **nano** or **vi**) by running: 
**sudo (text-editor-of-your-choice) /etc/kibana/kibana.yml**
  - Change/uncomment/add **server.port: 5601**
  - Change/uncomment/add **server.host: '(Your Private IP)'
  - Change/uncomment/add **elasticsearch.hosts: ["http://(yourprivateIP):9200"]
* All of these configs are meant to make it so that your system points to the right Elasticsearch-- it would be weird if you were using someone else's IP, right?
### Starting Kibana
* To start Kibana, we use the same logic of the **sudo service (service) (option)**, where (service) is kibana, and (option) is start... which would look like: **sudo service kibana start**
* One gotcha here is that Kibana may not start up immediately-- so what you need to do is give it about 3-5 minutes. It may say that it is running but it has not started yet-- if after 3-5 minutes it still says that it has not started yet, I recommend running the following command: **sudo service kibana restart**-- it should start up very quickly after that. 
* Otherwise, if it doesn't start up-- don't hesitate to also check the config file and make sure you didn't misconfigure something. 
### Installing/Starting Beats (metricbeat)
* Running **sudo apt-get install metricbeat** will get you Beats, running **sudo (text editor) /etc/metricbeat/metricbeat.yml** and changing **output.elasticsearch** to your IP instead of localhost-- it will use your server instead.
* Running **sudo service metricbeat start** will start metricbeat, and will begin monitoring your server.

### Shipping data (for Logstash) 
* First things first: Creating a config file for Logstash:
* Before creating the config file, either download the information from the site or run **wget https://s3.amazonaws.com/logzio-elk/apache-daily-access.log** so you have information to point to.
* **sudo (text editor) /etc/logstash/conf.d/apache-01.conf**
* The file should look like (with the path changed to /home/(yourname)/apache-daily-access.log)
``` 
input {

file {

path => "/home/(yourname)/apache-daily-access.log"

start_position => "beginning"

sincedb_path => "/dev/null"

}

}

filter {

grok {

match => { "message" => "%{COMBINEDAPACHELOG}" }

}

date {

match => [ "timestamp" , "dd/MM/yyyy:HH:mm:ss Z" ]

}

geoip {

source => "clientip"

}

}

output {

elasticsearch {

hosts => ["localhost:9200"] (Personally, I changed this to my private IP instead of leaving it on localhost)

}

}
```
* From here, you can run **sudo service logstash start** to start logstash. 
### Tests to make sure things work/function right
* Here are a couple tests-- not too many-- to make sure things work:
1) Go to Stack Management ==> Kibana ==> Index Patterns
   - From there, when creating an index pattern, try to do logstash-* (It should find it... if not, check your config file. Personally, Instead of sincedb_path, I accidentally put sinceb_path and had to fix that in the config file. )
2) Go to the Discover Tab in Kibana to make sure the data you imported actually works. If not, again-- check to make sure files and configs are done correctly.
3) Going to your http://(privateip):5601 address should work-- will have to troubleshoot if this doesn't work.