This section provides all information needed to install the ProcessMaker server the right way to be able to use it with the plugin and GLPI.

We are going to use the community edition of ProcessMaker: http://www.processmaker.com/community-support
We are also doing a lot of references to the wiki: http://wiki.processmaker.com/2.8/Community%20Edition

Notes:
 
1. We are currently using the 2.5.2 release on production server.
2. It is possible to use release 2.8.0,  
3. ProcessMaker server is not relocatable (i.e. it is not possible to install it in a sub-folder of the web server for example: "http://my.server.com/processmaker/...", it must be in a root folder by itself like explained in the wiki). 
4. ProcessMaker server and GLPI server must share the same mySQL instance (there are currently some SQL requests that use this to perform some SELECT cross databases)
 
## Instruction to install:

1. ProcessMaker on Linux: [ProcessMaker Linux Installation](http://wiki.processmaker.com/index.php/3.0/ProcessMaker_Generic_Installation)
2. ProcessMaker on Windows/Apache: [ProcessMaker Windows/Apache Installation](http://wiki.processmaker.com/index.php/3.0/ProcessMaker_Windows_Installation)
3. [[ProcessMaker on Windows/IIS]]
4. [[Post-installation instruction]]

