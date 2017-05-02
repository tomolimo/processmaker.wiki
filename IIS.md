1. Download the 2.8 tar.gz archive from [ProcessMaker 2.8 archive](http://sourceforge.net/projects/processmaker/files/ProcessMaker/2.8)
1. Install it as it is explained in the ProcessMaker wiki doing a manual install (like this you can master what is really done). 
1. Create a new web site in IIS, pointing it to <PROCESSMAKER_DIR>\workflow\public_html.
1. You need to define the binding for this newly created web site: either bind it to a specific port (for example: 8080). Or either use the default port (=80) and a host name (=Virtual Host, =DNS Alias). Host Name is needed if you decide to install ProcessMaker on the same server than GLPI.
1. Don't forget to define the PHP runtime. I'm using [PHP Manager](https://phpmanager.codeplex.com/) to do this.
1. Don't forget the rewrite rule! Rewrite Module must be already installed. It's in the web.config file:

> \<rule name="ProcessMaker Rule" stopProcessing="true">  
> > \<match url="^.*/(.*)$" ignoreCase="true" />  
> > \<action type="Rewrite" url="app.php" />  

> \</rule>

**You may now configure your ProcessMaker installation:**  <http://wiki.processmaker.com/index.php/3.0/ProcessMaker_Generic_Installation#Step_4:_Installation_Wizard>

Beware that you must use the same mySQL instance than GLPI DB.
