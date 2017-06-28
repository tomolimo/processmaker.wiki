This section is under construction

# Install and configuration
### ProcessMaker

Copy content of zipped file processmaker_debug_triggers.zip into processmaker installation folder
You should get a new folder in workflow/public_html/ named triggers

### XDebug
1. Install on the PM server the xDebug PHP extension from https://xdebug.org/docs/install (choose the method that fits your operating system)
1. Configure xDebug extension like following:
> [php_xdebug]   
> zend_extension = "pathtoxdebugext/php_xdebug.dll"  
> xdebug.remote_enable = 1  
> xdebug.remote_handler = dbgp  
> xdebug.remote_host = _ip_address_of_your_visual_studio_code_  
> xdebug.remote_port = 9000  
> xdebug.remote_mode = req  
> xdebug.remote_autostart = 1  
> ;xdebug.remote_log="c:\temp\xd.log"  
> xdebug.auto_trace = off  
> xdebug.collect_assignments = on  
> xdebug.collect_return = on  
> xdebug.collect_vars = on  
> xdebug.dump_undefined = on  

Note: _ip_address_of_your_visual_studio_code_ is the IP address of your machine from which you want to start debugging. It's the machine hosting the Visual Studio Code. Don't use the `xdebug.remote_connect_back` option as it will get the ip address of the GLPI server, and not the ip address of the VSC machine.

### VSC
1. Install Visual Studio Code from https://code.visualstudio.com/ on the client machine
1. Start VSC, and install "PHP Extension Pack" (writer Felix Becker) from marketplace
1. 'Open Folder' or 'Create a folder' like `/pm/`
1. Switch to 'Debug' view
1. Start a debug session (it will propose you to choose an environment, select PHP), verify that the 'launch.json' file is like following (adding serverSourceRoot and localSourceRoot): 
```   
{
   "version": "0.2.0",
   "configurations": [
      {
         "name": "Listen for XDebug",
         "type": "php",
         "request": "launch",
         "port": 9000,         
         "serverSourceRoot": "_local_path_to_pm_folder_on_server_used_by_xdebug_",
         "localSourceRoot": "_remote_path_to_pm_folder_on_server_used_by_vsc_"
      },
      {
         "name": "Launch currently open script",
         "type": "php",
         "request": "launch",
         "program": "${file}",
         "cwd": "${fileDirname}",
         "port": 9000
      }
   ]
}   
```

Example of paths for me:
_local_path_to_pm_folder_on_server_used_by_xdebug_: L:\\inetpub\\wwwroot\\pm
_remote_path_to_pm_folder_on_server_used_by_vsc_: \\\\glpi.com\\l$\\inetpub\\wwwroot\\pm

# Debug session

1. In VSC Explorer, open file `_remote_path_to_pm_folder_on_server_used_by_vsc_/workflow/engine/classes/class.wsBase.php`
1. Go To line 2323
1. Toggle a breakpoint
1. You may disable the 'Everything' breakpoint which is set by default, it's in the 'Debug' view and in the breakpoint list (bottom left).
![image](https://user-images.githubusercontent.com/7569958/27330713-e35b4ed8-55ba-11e7-8c84-33118d0d15b6.png)

1. Start GLPI in your browser
1. go to 'Automatic Actions', open pmusers form.
1. Click on 'Execute', and you should see your VSC with a breakpoint

