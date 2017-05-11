## Issue
My groups in GLPI:    
[[images/Tutorial Groups.png]]    
are not synchronized into PM:       
[[images/PM server empty group list.png]]    

***

## Solution
### 1. To be synchronized the groups must be at least visible to 'Tasks' and contain 'Users'
[[images/group settings.png]]    
If you want the groups to be notified, don't forget to set the 'Can be notified' to Yes.
### 2. The 'pmusers' automatic action in 'Setup > Automatic actions' must be either manually executed or scheduled
[[images/pmusers settings.png]]    
After an execution (auto or manual), in the Logs tab of the action, you should be able to see the updated groups.    
[[images/pmusers logs.png]]
### 3. Check also in PM server
[[images/PM server tutorial group list.png]]   
You should see the groups and the users inside the groups.