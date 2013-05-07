# Plugin-Installation
The main plugin is the brain of calladmin.  
The plugin provides all the features the modules are using and thus is needed for all of them.  


## Installation
1. Download the full package with the compiled plugin [here](http://vs.gugyclan.eu:8000/job/CallAdmin/) (grab the gameserverpackage).
2. Upload all files to your gameserver (skip the calladmin_ts3 module or read [here](https://github.com/Impact123/CallAdmin/wiki/Ts3module-Installation) how to install it)
2. Get the optional [Plugin updater](http://forums.alliedmods.net/showthread.php?t=169095), we highly recommend you to use it  
3. Open `../addons/sourcemod/config/databases.cfg` and add a new entry with the key `CallAdmin`  
4. Restart your server or change the map to reload the databases.cfg file  
5. Put `calladmin.smx` in your `../addons/sourcemod/plugins` directory  
6. Put `calladmin.phrases` in your `../addons/sourcemod/translations` directory  
7. Load the plugin or change the map, the plugin will create an file named `plugin.calladmin.cfg` in your `../cfg/sourcemod` folder  
8. Edit the config to your purposes  
9. You are done