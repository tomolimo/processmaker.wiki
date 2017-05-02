## PHP compatibility

* ProcessMaker 3.0.1.8 does NOT support PHP 7.
* ProcessMaker 3.0.1.8 is currently compatible with version 5.5.33+ or 5.6+. We are currently using PHP 5.6.30.


## MySQL compatibility

* ProcessMaker is not compatible with MySQL STRICT mode, which is enabled by default in MySQL 5.7. Read the Turning Off MySQL STRICT Mode section to learn how to disable it. Since MySQL 5.7 is NOT part of any official ProcessMaker stack, the application has not been tested entirely in this version of MySQL. Therefore, ProcessMaker may not run correctly even if STRICT mode is disabled.
* ProcessMaker 3.0.1.8-RE-1.2 does support MySQL 5.5+, 5.6+. Currently we are using 5.7.17 (but beware of above note).

## MariaDB compatibility

* Currently not tested with it, but I'll be happy to receive your own test results.

## ProcessMaker System Configuration screen copy
[[images/System information.png]]