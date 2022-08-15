
### Installation
* Stop your Server
* Put the jar in the /plugins/ directory
* Start the server again. 

### Commands & Permissions

**This wiki is based on version 1.0.1**

Give access to all Commands `playerlogs.command.*`

* /playerlogger getlogs <Username> - Get logs of a player from database - `transfer.command.getlogs`
* /playerlogger transfer - Transfer your database logs from SQLite Database to MySQL Server Database - `playerlogger.command.transfer`
* /playerlogger firstjoinlocation - Get the first joining coordinates of a player - `playerlogger.command.firstjoinlocation`
* /playerlogger lastlogoutlocation - Get the location where player logged out - `playerlogger.command.lastlogoutlocation`

**Not Added Commands**

**Warning**: This command can only be ran once. You need to change a boolean in the config to retry the command
* /plogs purge <Player> - Purge the logs of a player from database. 

**Warning**: Plugin will still store his data on next login. To prevent this give them the bypass permission

### Features and Bug Fixes to be done
* Add Alias to the main command
* Add Support to Bungeecord/Proxy Servers
* Clean Up and arrange a lot of code
* Add Chat Logging System
* Add Command Logging System
