
### Installation
* Stop your Server
* Put the jar in the /plugins/ directory
* Start the server again. 

### Commands & Permissions

**This wiki is based on version 1.1-ALPHA**

Give access to all Commands `playerlogs.command.*`

* /plogs <Username> - Get logs of a player from database - `playerlogs.command.playerlogs`

**Not Added Commands**
* /plogs transfer - Transfer your data from SQLite Database to MySQL (Not Added) 

**Warning**: This command can only be ran once. You need to change a boolean in the config to retry the command
* /plogs purge <Player> - Purge the logs of a player from database. 

**Warning**: Plugin will still store his data on next login. To prevent this give them the bypass permission

### Features and Bug Fixes to be done

* Fix MySQL Connection issue
* Add Support to Bungeecord/Proxy Servers
* Log the first join coordinates and world of the player
* Log the log out coordinates and world of the player
* Clean Up and arrange a lot of code
* Add Chat Logginf System
* Add Command Logging System
