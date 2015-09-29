The Mysql module stores reports in tables on a mysql server. This open up many ways to use the report data from external sources like the web scripts. For example, the windows client uses the web scripts to retrieve calls.  



## Installation
1. Put `calladmin_mysql.smx` in your `../addons/sourcemod/plugins` directory  
2. Open `../addons/sourcemod/configs/databases.cfg` and add a new entry with the key CallAdmin (You can change this later on)
3. Load the plugin or change the map, the plugin will create an file named `plugin.calladmin_mysql.cfg` in your `../cfg/sourcemod` folder  
4. Edit the config to your purposes  
5. Reload the module if you changed the table name.
6. Setup the [Webscript-Installation](https://github.com/Impact123/CallAdmin/wiki/Webscript-Installation)  
7. You're done


## Requirements
* The base calladmin plugin
* The calladmin webscript


## Additional information
Here's an example of how the entry in the ```databases.cfg``` should look like
```sourcepawn
"CallAdmin"
{
    "driver"            "default"
    "host"              "yourhost.com"
    "database"          "CallAdmin"
    "user"              "CallAdmin"
    "pass"              ""
}
```