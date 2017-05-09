Let's have a first tutorial with a very basic sample.


1. In PM server, in designer panel, create a new process: 'Test 1'
1. Edit it and create a task:    
[[images/process-sample-1-1.png]]    
1. Go to GLPI in the Process List, and "Synchronize Process List", you should be able to see the newly created process, Edit it, and go to 'Task List', and click on 'Synchronize Task list', and then you should be able to see the newly created task:    
[[images/process-sample-1-2.png]]    
1. Let's create some 'Variables' in the PM:    
[[images/process-sample-1-3.png]]
1. Let's create a dynaform using these variables:    
[[images/process-sample-1-4.png]]    
1. Note that 'Submit' button **must** have its id='btnGLPISendRequest', if you want that GLPI plugin will be able to detect end of task.    
[[images/process-sample-1-5.png]]    
1. define assignment rules for this task (select the GLPI user you want to use for the test):    



