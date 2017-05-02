**This section describes the Inbound rewrite rules.**

Rewrite Module must already be installed. 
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



