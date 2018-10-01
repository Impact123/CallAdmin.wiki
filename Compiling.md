CallAdmin depends on code from the projects listed below for its functionality. 
The repository already contains all the dependencies needed to compile so you can compile directly from the source code.  
Please read the [Compiling SourceMod Plugins wiki page](https://wiki.alliedmods.net/Compiling_SourceMod_Plugins) before you continue.  

CallAdmin needs to be compiled with at least Sourcemod 1.7. We currently use [snapshots](http://www.sourcemod.net/snapshots.php) of the stable 1.9 and dev 1.10 branches.  
We recommend you **use the stable 1.9 branch**, that's what we currently use for [releases](https://github.com/Impact123/CallAdmin/releases).

## All plugins
These dependencies are required for all plugins and/or modules  

### AutoExecConfig
[AutoExecConfig](https://github.com/Impact123/AutoExecConfig) is used to generate and update the plugin config files you find in the `cfg/sourcemod` folder.

### Updater
[Updater](https://forums.alliedmods.net/showthread.php?t=169095) is used to automatically update the plugin on servers where it's installed.

## Calladmin Ts3-Module
The steam module has the following additional dependencies.  

### System2
[System2](https://forums.alliedmods.net/showthread.php?t=146019) is used to get trackers from the web scripts.


## Calladmin Steam-Module
The steam module has the following additional dependencies.  

### MessageBot
[MessageBot](https://github.com/popoklopsi/MessageBot) is used to send messages via steam.

### System2
[System2](https://forums.alliedmods.net/showthread.php?t=146019) is used to fetch members from steam groups.
