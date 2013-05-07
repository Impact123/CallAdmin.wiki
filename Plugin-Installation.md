# Plugin-Installation

1. Download the full package with the compiled plugin [**here**](http://vs.gugyclan.eu:8000/job/CallAdmin/)
    * Grab the gameserverpackage.
1. Upload all files to your gameserver
    * Skip the calladmin_ts3 module or read [**here**](https://github.com/Impact123/CallAdmin/wiki/Ts3module-Installation) how to install it)
1. Get the optional [**Plugin updater**](http://forums.alliedmods.net/showthread.php?t=169095)
    * We highly recommend you to use it  
1. Open `../addons/sourcemod/config/databases.cfg` and add a new entry with the key `CallAdmin`  
1. Restart your server or change the map to reload the databases.cfg file  
1. Put `calladmin.smx` in your `../addons/sourcemod/plugins` directory  
1. Put `calladmin.phrases` in your `../addons/sourcemod/translations` directory  
1. Load the plugin or change the map
    * The plugin will create an file named `plugin.calladmin.cfg` in your `../cfg/sourcemod` folder  
1. Edit the config to your purposes  
1. You are done