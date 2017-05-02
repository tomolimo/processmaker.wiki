## Configuration for IIS

1. Create a new web site in IIS, pointing it to <PROCESSMAKER_DIR>\workflow\public_html.
1. You need to define the binding for this newly created web site: either bind it to a specific port (for example: 8080). Or either use the default port (=80) and a host name (=Virtual Host, =DNS Alias). Host Name is needed if you decide to install ProcessMaker on the same server than GLPI.



