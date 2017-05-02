This section provides all information needed to install the ProcessMaker server the right way to be able to use it with the plugin and GLPI.

We are using a modified version of the [ProcessMaker Community Edition](http://www.processmaker.com/community-support) which you can download from this [github repository](http://github.com/tomolimo/processmaker-server/releases/latest).

We are also doing a lot of references to the [ProcessMaker Wiki](http://wiki.processmaker.com/index.php/ProcessMakerDocumentation3_0).

Notes:
 
1. We are currently using the [3.0.1.8-RE-1.2 release](https://github.com/tomolimo/processmaker-server/releases/tag/3.0.1.8.RE.1.2) on our production server. This version is based on the Community Edition v3.0.1.8.
1. ProcessMaker server is not relocatable, i.e. it is not possible to install it in a sub-folder of a web server (for example: "http://my.server.com/processmaker/..."), it must be in a root folder by itself, like explained in the wiki (you may use a virtual host). 
1. ProcessMaker server and GLPI server may share the same mySQL instance, but it's not mandatory.
1. Notes regarding [[PHP and mySQL compatibility]]
 
## Instruction to install:

1. Download the ProcessMaker server from [here](http://github.com/tomolimo/processmaker-server/releases/latest)
1. Extract in the folder you want (usually one that can access your web server).
1. Configure virtual host on [Apache 2.2](http://wiki.processmaker.com/3.0/ProcessMaker_CentOS_RHEL_Installation#VirtualHost_in_Apache_2.2)
1. Configure virtual host on [Apache 2.4](http://wiki.processmaker.com/3.0/ProcessMaker_CentOS_RHEL_Installation#VirtualHost_in_Apache_2.4)
1. Configure virtual host on [[IIS]]
1. Set of [[Inbound rewrite rules]]
1. [Setting up of ProcessMaker server](http://wiki.processmaker.com/3.0/Windows_Manual_Installation#Step_6:_Setting_up_ProcessMaker)

[[Next post installations steps]]