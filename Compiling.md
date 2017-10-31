CallAdmin uses code from a few projects for its functionality, those are called dependencies.  
If you want to compile CallAdmin, you need to have those dependencies in your include folder.  
Please read [this](https://wiki.alliedmods.net/Compiling_SourceMod_Plugins) page before you continue.  
CallAdmin needs to be compiled with at least Sourcemod 1.7. We currently use [snapshots](http://www.sourcemod.net/snapshots.php) of the stable 1.8 and dev 1.9 branches.

**The latest CallAdmin development version contains all those dependencies**

## All plugins
These dependencies are required for all plugins and/or modules  

### AutoExecConfig
[AutoExecConfig](https://github.com/Impact123/AutoExecConfig) is used to generate and update plugin config files.

### Updater
[Updater](https://forums.alliedmods.net/showthread.php?t=169095) is used to automatically update the plugin on servers where it's installed.


## Calladmin Steam-Module
The steam module has the following additional dependencies.  

### MessageBot
[MessageBot](https://github.com/popoklopsi/MessageBot) is used to send messages with the steam bot.

### Socket
[Socket](https://forums.alliedmods.net/showthread.php?t=67640) is used to grab members from steam groups.
