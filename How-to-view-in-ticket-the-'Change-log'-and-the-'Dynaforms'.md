## Issue
In a ticket with an existing case (with a status of 'DRAFT', 'TO_DO', 'CANCELLED', 'COMPLETED'), you  would like to view the already done dynaforms and/or the changelog, but you can't see them, the tab panels are empty, like this:    
[[images/Empty-change log and dynaform view.png]]    

***

## Solution
You must define process permissions:    
### 1. Open your process in the Designer:
[[images/process-in-designer.png]]
### 2. Open process permissions:
[[images/process-permissions.png]]
### 3. Add permissions to the PM group (used to host all GLPI users):
[[images/GLPI users permissions.png]]    
If you need to add more users/groups, then you must create a new permission record.