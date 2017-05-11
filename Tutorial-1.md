Let's have a first tutorial with a very basic sample.


1. In PM server, in designer panel, create a new process: 'Tutorial 1'
1. Edit it and add a pool:    
[[images/process-tutorial1-pool.png]]     
1. add a task and a 'end event' to the pool    
And draw the lines between 'start event', task and 'end event'    
[[images/process-tutorial1-task.png]]    
1. Let's create some 'Variables' in PM server:    
[[images/process-sample-1-3.png]]
1. Let's create a dynaform using these variables:    
[[images/process-sample-1-4.png]]    
1. Note that 'Submit' button **must** have its id='btnGLPISendRequest', if you want that GLPI plugin will be able to detect end of task.    
[[images/process-sample-1-5.png]]    
1. Define assignment rules for this task (select the GLPI user you want to use for the test). This cannot be done if you have not executed the "Automatic action - pmusers" see [[Automatic actions]]    
1. Add the newly created dynaform to the 'Task 1' in the 'Steps' menu of the task.

***

1. Go to GLPI in the Process List, and "Synchronize Process List", you should be able to see the newly created process, Edit it, and go to 'Task List', and click on 'Synchronize Task list', and then you should be able to see the newly created task:    
[[images/process-sample-1-2.png]]    
1. Define the authorizations for this process: 'root entity' - 'super-admin' - 'R'
1. Activate this process
1. Go to an existing ticket, go to 'Process - Case' tab and pull-down the dropdown list: you should be able to select the 'Test 1' process. Then press Start:    
[[images/process-sample-1-6.png]]    



