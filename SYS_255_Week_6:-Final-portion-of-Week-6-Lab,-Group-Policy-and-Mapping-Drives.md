* 10/17/2019: This journal entry will include the documentation of how the Group policy was created and how the drive was mapped. The drive we are using, in our case, is the S: Drive. This is only the final portion of Lab 6-- there will be a separate section dedicated to this in our tech journal at a later point in time. 

### How To: Creating The Group Policy
* First and foremost, make sure you are on the ad02-[your_name] system. This may be called ad-assessment1-your_name, but we will refer to as ad02-[your_name] going forward. 
* We want to make sure that this group policy is not placed in the USERS portion of the main system, but the SYS-255 Organizational Unit --> Users section of SYS-255. Make sure that at this point, the Sales-Users group has been created, and the \\fs01 or \\FS01-your_first_name\Sales shares is already active. Only the user "Alice" should exist in this group thus far. 
* Once all prerequisites have been matched, you would go that Users portion in the SYS-255 O.U, right-click 'Users' and click "Create a GPO in this domain, and Link it here...". From here, you will name it, which in my case was "Users - Mapped Drives - Sales".
* Once it has been created, right click the policy you have named and click 'Edit' 
