Some case variables are injected into the case by the plugin. At ticket creation and/or updates, from central interface and/or simplified interface. They can be used in the running case to get info from GLPI or to give back some info to GLPI.

These case variables can be used anywhere where variables can be used (Dynaforms, Triggers, Conditions, ...) see <http://wiki.processmaker.com/3.0/Variables>.

|Variable Name & Description|R/W in Process|Event codes|Values|Notes
|-|-|-|-|-|
|**GLPI_ITEM_CAN_BE_SOLVED**: To inform the ticket that the case can be solved, otherwise, ticket solution can't be set if a case is still in 'TO_DO' status|Read/Write|1, 2, 3|0 or 1|1
|**GLPI_TICKET_ID**: Ticket ID|Read|1|a number|
|**GLPI_ITEM_TYPE**: Type of the object that hosts the case (in future will also contain 'Problem' and 'Change')|Read|1|'Ticket'|
|**GLPI_TICKET_REQUESTER_GLPI_ID**: GLPI ID of the requester of the Ticket|Read|1|a number|
|**GLPI_TICKET_REQUESTER_PM_ID**: ProcessMaker UID of the requester of the Ticket|Read|1|a string|
|**GLPI_TICKET_TITLE**: Ticket title (=name) field|Read|1|a string|
|**GLPI_ITEM_TITLE**: will be used to set the title of the item|Write|7|a string|
|**GLPI_TICKET_DESCRIPTION**: Ticket description (=content) field|Read|1|a string|
|**GLPI_TICKET_DUE_DATE**: Ticket Due Date|Read|1 + 4|'YYYY-MM-DD HH:mm'|
|**GLPI_TICKET_URGENCY**: Ticket Urgency field|Read|1 + 4|1 to 5|
|**GLPI_ITEM_IMPACT**: Ticket Impact field|Read|1 + 4|1 to 5|
|**GLPI_ITEM_PRIORITY**: Ticket Priority field|Read|1 + 4|1 to 5|
|**GLPI_TICKET_GLOBAL_VALIDATION**: Ticket global validation field (for 'none', 'waiting', 'accepted', rejected')|Read|1 + 4|1 to 4|
|**GLPI_TICKET_TECHNICIAN_GLPI_ID**: GLPI ID of the assigned technician of the Ticket|Read|1 + 6|a number|
|**GLPI_TICKET_TECHNICIAN_PM_ID**: ProcessMaker UID of the assigned technician of the Ticket|Read|1 + 6|a string|
|**GLPI_ITEM_ITIL_CATEGORY_ID**: ITIL category of the item (Ticket,...)|Read|1 + 4|a number|
|**GLPI_SELFSERVICE_CREATED**: Flag which exists only when case has been started via simplified interface|Read|2|1|
|**GLPI_URL**: URL of the GLPI web application (contains also doc root if needed)|Read|1 + 2|'http://hostname/folder'|
|**GLPI_SATISFACTION_QUALITY**: Satisfaction survey result|Read|5|0 to 5|
|**GLPI_ITEM_TASK_CONTENT**: Text to be used to set next task description and after task creation, it will be set to '' (empty string)|Read/Write|7|a string|
|**GLPI_ITEM_APPEND_TO_TASK**: Text to append to current solved task description and after routing, it will be set to '' (empty string)|Read/Write|7|a string|
|**GLPI_ITEM_SET_STATUS**: Can be used to change Ticket status|Write|7|1 to 12|
|**GLPI_NEXT_GROUP_TO_BE_ASSIGNED**: Is UID of ProcessMaker group used for next Task. Must be set in a process trigger before assignment of next task. See note below|Write|7|a string|
|**GLPI_TICKET_FOLLOWUP_CONTENT**: to create new followups in ticket, is the content|Write|7|a string|
|**GLPI_TICKET_FOLLOWUP_IS_PRIVATE**: to create new followups in ticket, is the private flag|Write|7|0 or 1|
|**GLPI_TICKET_FOLLOWUP_REQUESTTYPES_ID**: to create new followups in ticket, is the requesttypes_id|Write|7|a number|
|**GLPI_ITEM_TASK_ENDDATE**: to set the end date of next task in item|Write|7|'YYYY-MM-DD HH:mm:ss'|
|**GLPI_ITEM_TASK_STARTDATE**: to set the start date of next task in item|Write|7|'YYYY-MM-DD HH:mm:ss'|


Event codes:
1. Start of a case from central interface.
2. Start of a case from simplified interface.
3. At any time during case execution.
4. At any update of Ticket.
5. At satisfaction survey update.
6. When technicien assigned to ticket is deleted.
7. When a PM task is done. And before the next one 

Notes:
1. GLPI_ITEM_CAN_BE_SOLVED is set to 0 by plugin at case start, and is read by plugin whenever someone wants to solve the ticket. If at least one task of the process is 'to_do' and GLPI_ITEM_CAN_BE_SOLVED=0 then ticket cannot be solved. If you need to execute a process task after closing of ticket, then set this variable to 1 in the process (`@@GLPI_ITEM_CAN_BE_SOLVED=1;`).

Note 1: variables with TICKET in their names will be replaced in a near future (next release?) by ITEM to be more generic. Example: GLPI_TICKET_xxxx, will be replaced by GLPI_ITEM_xxxx    
Note 2: plugin maintains both user's IDs, as a PM process knows only the PM user's UID, and GLPI knows only the GLPI user's ID.    
Note 3: about **GLPI_NEXT_GROUP_TO_BE_ASSIGNED** => Is GUID of ProcessMaker group used for next Task. Must be set in a Process Maker trigger before assignment of next task. Must be used when:    
* Next Process Maker task assignment rule is 'Self Service' AND when several Process Maker groups have the rights to execute next task. 
or
* Next Process Maker task assignment rule is 'Self Service Value Based Assignment'. More info on http://wiki.processmaker.com/index.php/2.0/Tasks#Self_Service_Value_Based_Assignment

This variable can also be used at any time when a group is assigned to a task and this group is a subset of the people with the rights to execute next task.

Note: a case can run without these variables!