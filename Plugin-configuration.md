## Setup > General > Processmaker:
[[images/2015-06-17 15_27_10-GLPI - Setup.png]]

### PM server setup

1. Set server URL. Note that it **must** have a root domain in common with GLPI server URL. See below, GLPI URL definition. In our case PM and GLPI have the acme.com root domain in common. If 'None!' appear, then you **must** fix this before next steps of configuration.

[[images/2017-05-09 14_47_52-GLPI - Setup.png]]

2. Set workspace name (usually it's 'workflow')
3. Set PM administrateur name (=login) and password. This PM user must have the role System Administrator. By default this user is 'admin/admin'. I strongly advise to change it to something less known. If 'Test successful' doesn't appear, then you **must** fix this before next step of configuration.

### MySQL (or MariaDB) setup

4. Set SQL server hostname: it's used by the plugin to access the SQL DB of ProcessMaker server
5. SQLL user and password. If 'Test successful' doesn't appear, then you **must** fix this before next step of configuration.

### Miscellaneous settings
6. Set theme name: is one in ('glpi_classic', 'glpi_neoclassic').
7. Set main task category: in GLPI a task category can be set to any task. This main task category will serve as a root for all task categories used by PM plugin. A process name and task names in PM server will be mapped to task categories in GLPI, in a recursive manner: 'main task category > process name > task name'.
8. Set task writer: it will be the writer of the ticket tasks.
9. Set user group: this group defined at configuration time in PM server will host all the users of GLPI

### Maintenance mode
10. this is used to prevent access to 'ProcessMaker' tabs in tickets when you need to upgrade the plugin for example.

