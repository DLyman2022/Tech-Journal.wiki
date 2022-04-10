## Introduction to Attack + Overview
(They are both intertwined in the introduction)

The attack that I am going to show here should not be performed with malicious intent and is meant only for educational purposes as per the usage of the Caldera tool and the information used to emulate it (per the ([Mitre](https://attack.mitre.org/groups/G0033/)) link).

The attack(s) themselves are likely to have variety as each attack is likely to be similar in how it is pulled off, but different regarding the information pulled out. As it would go, the Poseidon Group will run targeted attacks to gather information from a number of company networks. Typically, this is done by spearphishing, as mentioned by [Secure List](https://securelist.com/poseidon-group-a-targeted-attack-boutique-specializing-in-global-cyber-espionage/73673/), as well as packaging it with types of embedded elements that can get executed. From here, they will exfiltrate the information they gather and then use it to blackmail the companies into a contract, acting as a sort of security firm-- which can likely be used for purposes relating to persistence, or gaining a foothold in the network. 

The attack that I am emulating uses at least 7 steps, which require execution, defense evasion, credential access, and numerous discovery techniques. This is the one and only scenario that I ran, which was designed to emulate the flow (minus exfiltration) of the attack based on the techniques provided by [Mitre ](https://attack.mitre.org/groups/G0033/). While the stakes are a lot different in this emulation process, there are a couple of prerequisites that may not necessarily be required in the actual attack (as the actual attack might be performed a lot differently in terms of Inital Access, gaining control, discovering, accessing credentials, as well as lateral movement, collection, and so on. Without further ado...


### Prerequisites
* Creating Sandcat Caldera agent for our Windows box to communicate with our Linux machine. 
* Making our machine vulnerable (Windows Firewall/Antivirus off).
* Make sure you have enough privileges (either by the user or the network) to execute every command.

(Quickly, the steps may be a bit out of order, but I am following this based on the ATT&CK Navigator Layers that you can find with the MITRE link) 
### Understanding (Mentioning the steps)
### Step 1: Execution (Powershell)
**1A** - Execution (TA0002) + Command and Scripting Interpreter: Powershell (T1059.001)

Normally, the Poseidon Group uses Information Gathering Tools (IGT), which includes the Powershell components, which of course means that Powershell is also the command/script interpreter that is used if it 'employs' components of it. For example, using Caldera the command used involved **powershell.exe -e <long string>**, it was able to run the command without a hitch during the Poseidon Group operation.

### Step 2: Defense Evasion (Masquerading)
**1A** - Defense Evasion (TA0005) + Masquerading - Match Legitimate Name or Location (T1036.005)

The tools used by Poseidon Group will make a grand attempt to spoof anti-virus processes, which will be used as a means for self-defense by the attackers. This doesn't really do much on my system solely due to the fact that there is nothing standing in the way of the operation, and therefore no defenses to evade-- it is simply there as if we were running this on a living environment. 

### Step 3: Credential Access (OS Credential Dumping) 
**1A** - Credential Access (TA0006) + OS Credential Dumping (T1003)

A big part of discovering what is on the system is to use conduct credential dumping operations towards the victims (which in this case is the Windows 10 machine), which has a large focus on obtaining the credentials belonging to domain and database servers. To gain this level of access means that you should be able to exploit more of the system. The real question here, of course, is what level do you get? That could (and probably will) determine exactly the level of access provided by the credentials, which could be a make-or-break situation if you get low or high-level credentials.   

### Step 4: Discovery (Domain and Local Accounts)
_Technically speaking, I can combine the next 4 steps into one 'conglomerate', but I figured it would be easier to read this way._ 

**1A** - Discovery (TA0007) + Account Discovery (Local + Domain) (T1087.001/.002)

(For the Domain)
The Poseidon Group will search for accounts that are an administrator (or even administrator-adjacent) whether they are on the local machine or the overarching network. This goes for both Local and Domain accounts, as one can provide privileges that may allow the user to establish persistence. 

The command that was run (but also failed) in Caldera during the operation was for the Domain users:

```
net user /domain net group /domain
(normally, you would run && between /domain and net group, but this time around it did fail)
```
(For local users)
The alternate command here, for a separate operation, was identifying local users (on the Windows 10 machine), which used the command `Get-WmiObject -Class Win32_UserAccount`. This provided the account type, a caption (if it had a domain, it would be like <domain>\<username>), which could read like EMUL\Administrator. Also, it provided the domain if the user was associated to one, an SID (security identifier), and then the (user)name of the user.

By finding accounts, there are plenty of ways to now get into the system-- this puts it at trying to figure out what account will get you what level of access. 

### Step 5: Discovery (Process Discovery)
**1A** - Discovery (TA0007) + Process Discovery (T1057)

For the most part, this would be post-compromise-- once the victim is compromised, Poseidon Group will list all running processes. By finding out the processes, the user can figure out what processes they might be able to use for persistence or otherwise. They can hijack processes, too, to stay hidden. This, of course, uses the very simple 'Get-Process' command on Windows (specifically with Powershell) to get all of the processes that it wants and/or needs.

### Step 6: Discovery (System Network Connections)
**1A** - Discovery (TA0007) + System Network Connections Discovery (T1049)

The Poseidon Group will obtain information, as well as save it, given the network interfaces and addresses for the victim. Overall, while it didn't explicitly show that it ran during the attack operation using Caldera, it provided no initial output. It ran, from my knowledge, in two separate instances-- the first one (shown below as an image) initiating and establishing a connection, while a second one (after the below image) essentially 'cleans up' the fact that it was there. (In other words, it cleans up its tracks.)

![image](https://user-images.githubusercontent.com/54783242/162596546-689d07f6-bade-463f-87d8-907175d3016a.png)

![image](https://user-images.githubusercontent.com/54783242/162596573-2553396c-0bce-4c7b-a11f-02b0da213435.png)


### Step 7: Discovery (System Service Discovery) 
**1A** - Discovery (TA0007) + System Service Discovery (T1007)

Lastly, albeit likely out of order, will involve a compromised victim having their running services discovered by the Poseidon Group-- much like the possibility of process hijacking and migration (to decrease the volume/noise caused by the attack), this can also happen with the services in the system. The command was ran in Caldera during the operation by using the following command: 

```
tasklist.exe && sc query && sc query state= all
```

This provided us with a litany of information, such as the image names, the Process ID (PID), the Session Name, and the Session #, among other things. Also, the query provides other information in a separate response with Service Name, and Display Name. This shows, in addition, the TYPE, whether the STATE is running or stopped, the Win32_EXIT_CODE (if it is stopped), CHECKPOINT, and WAIT_HINT-- it provides a lot of information whether or not it is being ran by an attacker. 