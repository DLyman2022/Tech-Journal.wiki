* 3/5/2021, Lab 5-1 
- Preliminaries: Make sure 192.168.80.137 (Kali box) can ping Target 1 (192.168.80.135)
- sudo msfdb init to start and initialize the console 
- msfconsole to open the console
- Create a workspace named sec335week5 by running **workspace -a sec335week5**, change to that workplace as need be by running **workspace <name>**. 
- Run **hosts** to find hosts, **services** to display services from the host(s) you have scanned.
## Searching Modules and Configuring Modules 
* To search modules, you can do such things numerous ways. For example, you can search modules by:
- search fakemodule
- search name:fakemodule type:exploit (widdles it down to exploits, as an example. Doing aux will widdle it down to auxiliary)
* To act on these modules presented to you, run **use <n>** which may be **use 0, use 2, use 350**, et cetera.
* You can run **exploit** and see if any work needs to be done (very likely there is something), otherwise this segways us to our next section...
### Configuring those modules post-search
* You can use **set <variable.name>** to set variables, such as RHOSTS ==> **set RHOSTS 192.168.80.135** would set the target server to our Target 1 box, or unset <variable.name> to either default or remove the variable set. If you are curious about what you can or need to set, run **show options** or **show info** to either show ONLY the options or just all information in general. 
## Closing notes/Resolutions
* One thing I will note here, as I didn't run into many pressing issues with these labs, that you will want to keep the 4444 port the same on Lab 5.2 (in regards to running the exploit/multi/samba/usermap_script), or you won't be able to open your session-- otherwise you can change LHOST, RPORT and RHOSTS without so much as a hitch.  
