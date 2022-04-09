## Introduction to Attack + Overview
(They are both intertwined in the introduction)

The attack that I am going to show here should not be performed with malicious intent and is meant only for educational purposes as per the usage of the Caldera tool and the information used to emulate it (per the ([Mitre](https://attack.mitre.org/groups/G0033/)) link).

The attack(s) themselves are likely to have variety as each attack is likely to be similar in how it is pulled off, but different regarding the information pulled out. As it would go, the Poseidon Group will run targeted attacks to gather information from a number of company networks. Typically, this is done by spearphishing, as mentioned by [Secure List](https://securelist.com/poseidon-group-a-targeted-attack-boutique-specializing-in-global-cyber-espionage/73673/), as well as packaging it with types of embedded elements that can get executed. From here, they will exfiltrate the information they gather and then use it to blackmail the companies into a contract, acting as a sort of security firm-- which can likely be used for purposes relating to persistence, or gaining a foothold in the network. 

The attack that I am emulating uses at least 7 steps, which require execution, defense evasion, credential access, and numerous discovery techniques. This is the one and only scenario that I ran, which was designed to emulate the flow (minus exfiltration) of the attack based on the techniques provided by Mitre[Mitre ](https://attack.mitre.org/groups/G0033/). While the stakes are a lot different in this emulation process, there are a couple of prerequisites that may not necessarily be required in the actual attack (as the actual attack might be performed a lot differently in terms of Inital Access, gaining control, discovering, accessing credentials, as well as lateral movement, collection, and so on. Without further ado...


### Prerequisites
* Creating Sandcat Caldera agent for our Windows box to communicate with our Linux machine. 
* Making our machine vulnerable (Windows Firewall/Antivirus off).
* Make sure you have enough privleges (either by user or the network) to execute every command.

### Understanding (Mentioning the steps)
### Step 1: Execution (Powershell)

### Step 2: Defense Evasion (Masquerading)

### Step 3: Credential Access (OS Credential Dumping) 

### Step 4: Discovery (Domain and Local Accounts)

### Step 5: Discovery (Process Discovery)

### Step 6: Discovery (System Network Connections)

### Step 7: Discovery (System Service Discovery) 

[^1]: https://securelist.com/poseidon-group-a-targeted-attack-boutique-specializing-in-global-cyber-espionage/73673/ 