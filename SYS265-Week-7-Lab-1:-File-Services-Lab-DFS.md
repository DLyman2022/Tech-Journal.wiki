* 3/16/2020 --> Lab06, File Services Lab DFS. Rundown for understanding: A week after adding a couple of new VMs, we add two Server Core 2019 VMs to the environment. The purpose of the lab is to configure, understand, and add file systems through both the new dfs1 and dfs2 environments. 

## Prerequisites 
* One of the first things that should be done is changing the WAN interface to the LAN interface on both dfs1 and dfs2. Everything else can be done using the **sconfig** command. On both systems, change the basic hostname to dfs1-yourname on the dfs1, and dfs2-yourname on dfs2. You will also want to change the DNS, Default Gateway and set the IP on both. 
* To change the DNS, Default Gateway and IP, select option 8. From there, choose the first Available Network Adapters (Index#1). To change the DNS, select option 2 and put in 10.0.5.5, or if you want to change all other settings, choose option 1. IF you choose option one, set your IP address to something that you will remember (10.0.5.x), and the Default Gateway to 10.0.5.2. Once everything has been set, make sure the computer name has already been changed, and select option 1, and enter in yourname.local. Make sure everything is set on both dfs1 and dfs2 before continuing. 

# File Server Role
* On the management server (mgmt01), add dfs1 and dfs2 to 'all servers', and then makes sure that the file server role is installed for both dfs1 and dfs2. This is rather easy-- as you would go to Manage ==> Add Roles and Features ==> File and Storage Services ==> File and iSCSI Services ==> File Server for both dfs1 and dfs2. Once both are completed, go to Computer Management on the dfs1 system, go to ==> System Tools ==> Shared Folders ==> Shares, and create a new share called dfs1, with a folder path of C:\dfs1 and the ability for admins to have full access, while others have read-only access. Do the same thing for dfs2, but replace the '1' with a '2'. 

## Test Section (#1) 
* On the WKS01 system under the named admin account (yourname-adm), run the following commands: **dir \\dfs1-yourname\dfs1\**, **echo "TESTFILE DFS1" > \\dfs1-yourname\dfs1\dfs1.txt**. Run the same command for dfs2, replacing the '1' for the '2' in each instance, and then run **cat \\dfs1-yourname\dfs1\dfs1.txt** and exchange the '1s' for '2s' whenever necessary. 
* Following this, just run hostname, pwd and whoami. 

## Installing DFS, Other Configurations
* This part will be rather crucial. First, install DFS Management Tools as a Remote Server Admin tool on mgmt01-yourname. To do this, Remote Desktop Services ==> Remote Server Administration Tools ==> Feature Administration Tools ==> File Services Tools ==> DFS Management Tools. In addition, add DFS Namespaces and DFS Replication by going down to File and Storage Services ==> File and iSCSI Services ==> DFS Namespaces and DFS Replication. Afterward, add the DFS Replication server role to bot the DFS1 and DFS2 systems by following the same steps as listed above, just without the DFS Namespaces.
* On the MGMT01 system, open the DFS Management Console, go to the Namespaces section and right-click it so that you can create a new DFS Namespace. Name the namespace "dfsshare", edit the share permissions so that it allows all users to read and write to a local path of C:\DFSRoots\dfshare. 
* From there, right-click your new namespace and call it "SYS265", whilst adding the Folder Target from DFS1 and DFS2. It will ask you if you replication group to sync the folder targets (Answer yes), which will afterward prompt you for the Replicate Folder for DFS Replications. Make sure the dfs1 and dfs2 are added to the DFS Replication Group, and set your primary member to DFS1-yourname, and set it to a Full Mesh topology. 

### Test Session #2
* Assuming everything is ready and set, go back to wks01 and run the whoami, hostname and ls \\yourname.local\dfsshare\SYS265, \\dfs1-yourname\dfs1 and \\dfs2-yourname\dfs2. You will notice, however, that dfs2.txt has disappeared when you run the final command. The next thing to do here is to create dfs-share1.txt on the yourname.local. 
* A set of commands that should be run for this test includes: 
- echo "DFSSHARE FILE1" >> \\yourname.local\dfsshare\SYS265\dfs-share1.txt
- ls \\yourname.local\dfsshare\SYS265 (continue to repeat this for the what's listed above

## Breaking Things
* In this part, power off the Network for DFS1-- repeat those same ls commands post-shutdown. DFS1 should fail, and add a file called dfs2-test2.txt on \\dfs2\dfs2. Once this is done, run the ls test for both DFS2 and the yourname.local system. Reconnect DFS1 and run ls on it twice-- the first time only two files will appear, but the second time all three files should appear. 
* After this has occurred, everything has been taken care of (server-wise), and you should now understand the basics of the DFS File Service-- but don't worry, this isn't the end of the road, there is still so much to learn.
