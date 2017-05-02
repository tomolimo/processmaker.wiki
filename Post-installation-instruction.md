**This section gives mandatory configuration steps to be able to use ProcessMaker with GLPI via the plugin.**

## Inbound rewrite rules

Rewrite Module must be already installed. 
### For Apache
The following lines of the configuration file must be modified:

    RewriteEngine On
    RewriteCond %{REQUEST_FILENAME} !-f
    RewriteRule ^(.*)$ /app.php [QSA,L]
Into

    RewriteEngine On
    RewriteCond %{REQUEST_FILENAME} !-f
    RewriteRule ^(.*)$ /glpi/app.php [QSA,L]

### For IIS
The following lines of the web.config file must be modified:

    <rule name="ProcessMaker Rule" stopProcessing="true">  
      <match url="^.*/(.*)$" ignoreCase="true" />  
      <action type="Rewrite" url="app.php" />  
      </rule>
Into

    <rule name="ProcessMaker Rule" stopProcessing="true">  
      <match url="^.*/(.*)$" ignoreCase="true" />  
      <action type="Rewrite" url="glpi/app.php" />  
      </rule>


## [Setting up of ProcessMaker server](http://wiki.processmaker.com/3.0/Windows_Manual_Installation#Step_6:_Setting_up_ProcessMaker)

[[Next post installations steps]]