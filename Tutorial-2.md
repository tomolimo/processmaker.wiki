Here, we'll learn how to configure and run a case from simplified interface (= self-service interface or post-only interface).

We are going to re-use the [[Tutorial 1]] sample.

Let's say that we would like to start a case from 'Tutorial 2' process for a category named '79000 - General' when creating a 'Request' ticket via self-service interface.

### In ProcessMaker
1. Open 'Tutorial 1' process
1. When in PM Designer, Save as current process
[[images/tutorial2-designer save as process.png]]
1. Input new title 'Tutorial 2'
1. Create a new dynaform, name it 'Sum-up form', and open it
1. Add a web control 'H1 title', and set label 'Request sum-up'
1. Add a 'T textarea' web control, and create variable 'UserRequestSumUp' (this name MUST be respected), set display mode to view.
[[images/tutorial2-textarea display mode.png]]
1. Add a submit button with the special id 'btnGLPISendRequest' (this id MUST be respected), and set label 'Send Request'.
[[images/tutorial2-sum-up form.png]]
1. Edit dynaform 'Task 1 form', and export it, then delete submit button.
1. Add a new task to the process:
[[images/tutorial2-add add new task.png]]
1. Create a custom trigger, name it 'SetUserRequestSumUp' (for example)
[[images/tutorial2-custom trigger.png]]    
Trigger code is:

```PHP
@@UserRequestSumUp = "Reminder of the request   
Last name:  ".@@LAST_NAME."  
First name: ".@@FIRST_NAME."  
Age:        ".@@AGE ;  

@@GLPI_ITEM_TITLE = "New user: ".@@LAST_NAME.", ".@@FIRST_NAME;
```

1. Create a new dynaform, name it 'Validation form', import previously exported 'Task 1 form' form definition
1. Select properties of the form itself, and set disply mode to view
[[images/tutorial2-form display mode.png]]
1. Open 'Task 1' task steps definition, drag drop from left side to right the 'Sum-up form' dynaform and order it like on the screencopy. Also drag drop the trigger on the 'Before Dynaform' event of the 'Sum-up form' dynaform.
[[images/tutorial2-task 1 steps.png]]
1. Open 'Task 2' task steps definition, and drag drop 'Validation form' dynaform from left to right.
[[images/tutorial2-task2 steps.png]]
1. Edit 'Assignment Rules' for 'Task 2', and add in 'Assigned users list' group 'Tutorial Group 1'
1. Save process

### In GLPI
1. Go to 'Setup > Dropdowns' menu and click on 'Ticket categories'
[[images/tutorial2-ticket categories.png]]
1. Edit the category you would like to use for the Tutorial 1 process
Set 'Visible in the simplified interface' to 'Yes', and 'Visible for request' to 'Yes', and save
[[images/tutorial2-general category.png]]
1. Edit the process in GLPI
Set 'Ticket type' to 'Request', and 'ITIL Category' to '79000 - General'
[[images/tutorial2-process definition.png]]
1. Edit 'Authorizations' so that users with a profile authorized on simplified interface will be able to start a case
[[images/tutorial2-authorizations.png]]
1. Start a GPI session using this post-only (or self-service) profile
1. Create a ticket
1. Select ticket type 'Request'
1. Select ticket category '79000 - General', and then the case should start, and you should get:
[[images/tutorial2-started case-1.png]]
1. Fill out the fields and click on the 'next step' link (upper right)
[[images/tutorial2-started case-2.png]]
1. Check that the sum-up reflect what you wanted to input (if not, then click on 'Previous Step', on change your inputs)
[[images/tutorial2-started case-3.png]]
1. Then click on the submit button, and you should get a new ticket, with a task assigned to 'Tutorial User 1'.
[[images/tutorial2-started case 4.png]]   
Also check the header tab of the ticket:  
The title and the descrition of the ticket should be the value computed in the trigger.
1. logout from GLPI, and login with TutorialUser1, You should be able to see in the 'Your planning' the task to be done. click on it, and you should go directly to the task
[[images/tutorial2-user1-task2.png]]  
The map:  
[[images/tutorial2-user1-task2-map.png]]  
You may click on the tasks, and you'll get some information about them.
The case history:  
[[images/tutorial2-user1-task2-case history.png]]
The change log (which is a history of the case variables:  
[[images/tutorial2-user1-task2-change log.png]]
The dynaforms:  
[[images/tutorial2-user1-task2-dynaforms.png]]
Which you may view by selecting one, and a click on 'Preview'.


### Remarks
1. As a matter of fact, the 'SetUserRequestSumUp' trigger could have been separated into two triggers: one for setting the 'UserRequestSumUp' variable, and one to set the title of the future ticket.
1. When a process is dedicated to be used in simplified interface, the last step MUST be a dynaform and have a field named 'UserRequestSumUp' (this field may be hidden). The value of this variable can be set in a trigger or by any possible means.
1. When in a task, there are several steps (or dynaforms), only the last one MUST have the button with the special id 'btnGLPISendRequest'.
