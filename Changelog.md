On this page you can see what has (or will be) changed between versions.  

## Development version
We don't push to master often.  
We make [our changes in the development branch](https://github.com/Impact123/CallAdmin/commits/development) and merge it into master on release.    
If you want to see what has changed since the last release you can simply go and [compare the master to the development branch](https://github.com/Impact123/CallAdmin/compare/master...development).  

## 0.1.9 (dev)
* `Plugin` [Add latvian language](https://github.com/Impact123/CallAdmin/commit/f2277dc9e910b6fc23b8d6beb334dbb2baf76b24)
* `Plugin-Steam` [Add additional check for existence of the 'System2_URLEncode' native](https://github.com/Impact123/CallAdmin/commit/4ebdf969a6be8a9d97e52ec3a23fc6ab25e8d1af)
* `Plugin-Steam` [Add support for recipient list shuffling ](https://github.com/Impact123/CallAdmin/commit/b9ec1268b91d047cf49c2668cd568e92f884434e)
* `Plugin` [Build log file path for CallAdmin_LogMessage in AskPluginLoad2 instead of OnPluginStart](https://github.com/Impact123/CallAdmin/commit/fe60a5e23b5a47d45af531b54d9c3551e548c5e4)
* `Plugin-Mysql` [Update mysql module: Replace database escapes with db.Format(), Don't cache server data retrieved via CallAdmin, fetch when needed](https://github.com/Impact123/CallAdmin/commit/ae11e25d199d38d1c0585e99dd05d9fc74730c13)
* `Plugin-Mysql` [Add a check after connecting for the dbi driver and fail if it's not mysql](https://github.com/Impact123/CallAdmin/commit/e291dacae37b8f74b3aed505e9d551e61c85756b)
* `Plugin-Usermanager` [Add simplified chinese translation](https://github.com/Impact123/CallAdmin/commit/7619c59f7779c9497b5f3a01cf9c647b4af3314f)
* `Webscript-Ts3` [Update TeamSpeak3 Library to 1.1.33](https://github.com/Impact123/CallAdmin/commit/5806efa6a5156f1342f5c7bb1be286ff4ed5f24a)
* `Plugin` [Show recently reported players as a disabled menu item](https://github.com/Impact123/CallAdmin/commit/9cf8cea12ae3d751d0c9f8ad305568e44b921ec1)
* `Plugin` [Add new admin action option to notify in addition to reporting](https://github.com/Impact123/CallAdmin/commit/453e6f1c5f3bb5654c829502775ecd07c9e41e6e)
* `Plugin-Ts3` [Allow client poking](https://github.com/Impact123/CallAdmin/commit/4a5855b260a9e7059d32917a150e668c3594d669)
* `Plugin-Mysql`/`Webscripts` [Use utf8mb4](https://github.com/Impact123/CallAdmin/commit/f480ef3c6300b1e933fd19bbb023f018e07a3e69)
* `Webscripts` [Add initial cors support](https://github.com/Impact123/CallAdmin/commit/480f7a047bb65c7ce0d9fc75f90ce5439e947a2f)
* `Webscripts`[Replace app.config.php files with app.config.example.php](https://github.com/Impact123/CallAdmin/commit/bec7a6dcd166bc460dda9bf740841b7f987391c2)
* `Plugin-Test` [Multiple enhancements](https://github.com/Impact123/CallAdmin/commit/3c27d5f5f3d662c2486ee9d5525cd3beec88565f)
* `Plugin-Ts3` [Fix sServerIP's size being too small](https://github.com/Impact123/CallAdmin/commit/9764cd89048caba96e3ae9e728d7af23fce26335)

## 0.1.8
* `Plugin-Steam` [Make system2 dependency optional](https://github.com/Impact123/CallAdmin/commit/f736c9e21bd728b0b6834faf29a7f1a791975ccc)
* `Plugin-Steam` [Add support for new MessageBot version](https://github.com/Impact123/CallAdmin/commit/0645c19b9fdbc0b6cb2a8d2cf3d754c9a07093b9)
* `Plugin-Steam` [Move convar related code from OnPluginStart to OnConfigsExecuted](https://github.com/Impact123/CallAdmin/commit/00e019b51b6ad9c8243771e01bff65e7e972b6c9)
* `Plugin` [Fix that getting an empty client select menu counts as report](https://github.com/Impact123/CallAdmin/commit/5826023458b9d7ffb5a4ff8abdccf6f5138c817a)

[Compare changes from 0.1.7 to 0.1.8](https://github.com/Impact123/CallAdmin/compare/0.1.7...0.1.8)  
[Release notes](https://forums.alliedmods.net/showpost.php?p=2622448&postcount=1782)


## 0.1.7
* `Plugin-Ts3` [Fix bug where reason is empty](https://github.com/Impact123/CallAdmin/commit/5a5120dbd30992fc7ac372ce2c4af5424de8f507)

[Compare changes from 0.1.6 to 0.1.7](https://github.com/Impact123/CallAdmin/compare/0.1.6...0.1.7)  
[Release notes](https://forums.alliedmods.net/showpost.php?p=2618013&postcount=1763)


## 0.1.6
* `Plugin-Steam` Switch from sockets to system2 to fetch group members with HTTPS
* `Plugin-Ts3` Switch from sockets to system2 to fetch group members with HTTPS
* `Plugin-Steam` Add missing checks to GetClientAuthId calls
* `Plugin-Mysql` Add missing checks to GetClientAuthId calls
* `Plugin-Ts3` Add missing checks to GetClientAuthId calls
* `Plugin-Mysql` Decrease entry pruning timer from 600 to 60 seconds
* `Whole system` Move includes to include directory and add all external dependencies
* `Plugin` Update hostip to ip conversion logic
* `Plugin-Steam` Add feature to [list local recipient list](https://github.com/Impact123/CallAdmin/wiki/Commands#listing-recipients)
* `Plugin-Steam` Fix that reasons list isn't cleared on reload
* `Whole system` Replace PrintToClient and PrintToServer with ReplyToCommand inside command callbacks
* `Plugin-Steam` Add missing call to clear recipients list on reload
* `Plugin-Steam` Add info message to list recipients command when list is empty
* `Plugin-Steam` Add info message to list recipients command when recipient is not in messagebot's list
* `Plugin` Add check if client index is valid to ChatListener callback
* `Plugin` Add russian phrases

[Compare changes from 0.1.5 to 0.1.6](https://github.com/Impact123/CallAdmin/compare/0.1.5...0.1.6)  
[Release notes](https://forums.alliedmods.net/showpost.php?p=2617369&postcount=1762)


## 0.1.5
* `Whole system` Ported all plugins and include files to transitional syntax introduced with sourcemod 1.7
* `Plugin` Added basic support for report handling
* `Plugin` Added `sm_calladmin_reload` command to reload reasons file
* `Plugin` Added french phrases
* `Plugin` Added `sm_calladmin_steam_reload` command to reload steamid and group file
* `Plugin-Steam` Added basic support for report handling
* `Plugin-Steam` Set default method to the web api method
* `Plugin-Steam` Added string representation of result code and send method to failed message log
* `Plugin-Steam` Added support for new SteamID type
* `Plugin-Steam` Implement max recipient limit
* `Plugin-Steam` Fixed an http error while fetching group members
* `Plugin-Steam` Removed the http response check for a xml string
* `Plugin-Api` Added native `Calladmin_GetReportID`
* `Plugin-Api` Added forward `Calladmin_OnReportHandled`
* `Plugin-Mysql` Add protected flag to sensitive cvars
* `Plugin-Mysql` Removed max convar bounds of `sm_calladmin_entrypruning_ohphaned` convar
* `Plugin-Mysql` Fixed name of version convar
* `Plugin-Mysql` Fixed a late loading bug with sm_calladmin_table_name
* `Plugin-Ts3` Add protected flag to sensitive cvars
* `Plugin-Ts3` Fixed trying to disconnect socket handle twice
* `Plugin-Usermanager` Added state invalidation when a client leaves the server
* `Plugin-Test` Added report with a random reason
* `Plugin-Test` Added client verification check
* `Webscripts` Added detailed information to error outputs
* `Webscripts` Added Support for new SteamID type
* `Webscript-Ts3` Fixed a bug where it's possible that, for example in onlinecount.php, admins are counted multiple times
* `Webscript-Ts3` Add support for muted channels

[Compare changes from 0.1.4 to 0.1.5](https://github.com/Impact123/CallAdmin/compare/0.1.4...0.1.5)  
[Release notes](https://forums.alliedmods.net/showpost.php?p=2368757&postcount=1378)

## 0.1.4
* `Plugin` Updated translation
* `Plugin` Added missing race-condition check to chatlistener (own reason)
* `Plugin` Added say2 command to chatlistener
* `Plugin` Added forward `CallAdmin_OnLogMessage`
* `Plugin-Ts3` Changed logerror to calladmins own logmessage function
* `Plugin-Ts3` Fixed that trackercount was incremented instead of set
* `Plugin-Ts3` Fixed an error where information in the message were cut or missing due to too small buffers
* `Plugin-Steam` Fixed an error where groups could not be used due to too small buffers
* `Plugin-Steam` Changed logerror to calladmins own logmessage function
* `Webscript-Ts3` Fixed wrong order of steamid/name
* `Webscript-Ts3` Updated deprecated keycheck to new serverkey based one
* `Plugin-Mysql` Fixed automatic database upgrading errors on a fresh install
* `Plugin-Steam` Added connect link inside steam message
* `Plugin-Steam` Made group config file header instruction more specific
* `Webscript-Rss` Added RSS webscript

[Compare changes from 0.1.3 to 0.1.4](https://github.com/Impact123/CallAdmin/compare/0.1.3...0.1.4)  
[Release notes](https://forums.alliedmods.net/showpost.php?p=2093865&postcount=454)

## 0.1.3
* `Plugin` Added command `sm_calladmin` as an alternative to `sm_call`
* `Plugin` Deprecated phrases NoTrackers and AdminsAvailable 
* `Plugin` Splitted mysql functionality into mysql-module
* `Plugin-Mysql` Added module mysql
* `Plugin` Added convar `sm_calladmin_reporttime`
* `Plugin` Implemented persistent storage of antispam timestamps via clientprefs
* `Plugin` Implemented support for an unlimited amount of reasons via a config file
* `Plugin` Removed convar `sm_calladmin_reasons`
* `Plugin` Increased reason size from 48 to 128`
* `Plugin-Steam` Fixed that windows line endings weren't being removed
* `Plugin-Steam` Added support for end of line comments
* `Plugin-Ts3` Added support for TrackerCount
* `Plugin-Usermanager` Added usermanager module
* `Plugin-Api` Added native `ReportClient`
* `Plugin-Api` Added forward `OnServerDataChanged`
* `Plugin-Api` Added support for non client reports
* `Plugin-Api` Added pseudo forward `OnRequestTrackersCountRefresh`
* `Plugin-Api` Added forward `CallAdmin_OnReportPre` to block calls
* `Plugin-Api` Added native `CallAdmin_LogMessage`
* `Plugin-Mysql` Added new table `*_Settings` to store version numbers etc
* `Plugin-Mysql` Added support for automatic database upgrades
* `Plugin-Mysql` Added support for serverkeys
* `Webscript` Added support for serverkeys

[Compare changes from 0.1.2A to 0.1.3](https://github.com/Impact123/CallAdmin/compare/0.1.2A...0.1.3)  
[Release notes](https://forums.alliedmods.net/showpost.php?p=1985704&postcount=215)

## 0.1.2A
* `Plugin` Fixing bug that no clients are available  

[Compare changes from 0.1.1A to 0.1.2A](https://github.com/Impact123/CallAdmin/compare/0.1.1A...0.1.2A)

## 0.1.1A
* `Plugin` Fixing bug that clients can select replay clients
* `Plugin` Fixing bug that reports won't be send when admin_action is block, whether or not admins are available
* `Plugin` Added a fallback to the default database config if key CallAdmin doesn't exist
