## Introduction to Attack + Overview
(They are both intertwined in the introduction)

The attack that I am going to show here should not be performed with malicious intent and is meant only for educational purposes as per the usage of the Caldera tool and the information used to emulate it (per the ([Mitre](https://attack.mitre.org/groups/G0033/)) link).

The attack(s) themselves are likely to have variety as each attack is likely to be similar in how it is pulled off, but different regarding the information pulled out. As it would go, the Poseidon Group will run targeted attacks to gather information from a number of company networks. Typically, this is done by spearphishing, as mentioned by [Secure List](https://securelist.com/poseidon-group-a-targeted-attack-boutique-specializing-in-global-cyber-espionage/73673/), as well as packaging it with types of embedded elements that can get executed. From here, they will exfiltrate the information they gather and then use it to blackmail the companies into a contract, acting as a sort of security firm-- which can likely be used for purposes relating to persistence, or gaining a foothold in the network. 

The attack that I am emulating uses at least 7 steps, which require execution, defense evasion, credential access, and numerous discovery techniques. This is the one and only scenario that I ran, which was designed to emulate the flow (minus exfiltration) of the attack based on the techniques provided by Mitre[Mitre ](https://attack.mitre.org/groups/G0033/). While the stakes are a lot different in this emulation process, there are a couple of prerequisites that may not necessarily be required in the actual attack (as the actual attack might be performed a lot differently in terms of Inital Access, gaining control, discovering, accessing credentials, as well as lateral movement, collection, and so on. Without further ado...


### Prerequisites
* Creating Sandcat Caldera agent for our Windows box to communicate with our Linux machine. 
* Making our machine vulnerable (Windows Firewall/Antivirus off).
* Make sure you have enough privleges (either by user or the network) to execute every command.

(Quickly, the steps may be a bit out of order, but I am following this based on the ATT&CK Navigator Layers that you can find with the MITRE link) 
### Understanding (Mentioning the steps)
### Step 1: Execution (Powershell)
**1A** - Execution (TA0002) + Command and Scripting Interpreter: Powershell (T1059.001)

Normally, the Poseidon Group uses Information Gathering Tools (IGT), which includes the Powershell components, which of course means that Powershell is also the command/script interpreter that is used if it 'employs' components of it. For example, using Caldera the command used was: 

```

```
### Step 2: Defense Evasion (Masquerading)
**1A** - Defense Evasion (TA0005) + Masquerading - Match Legitimate Name or Location (T1036.005)

### Step 3: Credential Access (OS Credential Dumping) 
**1A** - Credential Access (TA0006) + OS Credential Dumping (T1003)

### Step 4: Discovery (Domain and Local Accounts)
_Technically speaking, I can combine the next 4 steps into one 'conglomerate', but I figured it would be easier to read this way._ 

**1A** - Discovery (TA0007) + Account Discovery (Local + Domain) (T1087.001/.002)


### Step 5: Discovery (Process Discovery)
**1A** - Discovery (TA0007) + Process Discovery (T1057)

### Step 6: Discovery (System Network Connections)
**1A** - Discovery (TA0007) + System Network Connections Discovery (T1049)

### Step 7: Discovery (System Service Discovery) 
**1A** - Discovery (TA0007) + System Service Discovery (T1007)

