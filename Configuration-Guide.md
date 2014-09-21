The `glowstone.yml` file allows you to edit your server settings. It can be found by default in the `config` folder. 

# Guide
## server
### ip
Default: blank  
Type: string  
Description: Binds an IP for the server to listen on.  
### port
Default: 25565  
Type: integer (1-65534)  
Description: The port the server is listening on  
### name
Default: Glowstone Server  
Type: string  
Description: The name of the server (displayed in queries)  
### log-file
Default: logs/log-%D.txt  
Type: string (relative file path)  
Description: Where the log is stored relative to the server folder  
### online-mode
Default: true  
Type: boolean  
Description: Checks players against Mojang's account database. Hackers with fake accounts can connect if this is false. Only disable this if you know what you are doing.  
### max-players
Default: 20  
Type: integer (0-2147483647)  
Description: The maximum number of players that can play on the server at the same time  
### whitelisted
Default: false  
Type: boolean  
Description: Enables a whitelist, only allows ops and those in white-list.json  
### motd
Default: Glowstone Server  
Type: string (0-59 characters)  
Description: Message shown in server list below the name  
### shutdown-message
Default: Server shutting down.  
Type: string  
Description: The kick message to players when the server is stopped.  
### use-jline
Default: true  
Type: boolean  
Description: Enables jline. Disable this if you're having compatibility issues with the console.  
## folders
### plugins
Default: plugins  
Type: string (relative folder)  
Description: The folder plugins are read from  
### update
Default: update  
Type: string (relative folder from plugins folder)  
Description: On server start, jars are copied from here to the plugins folder if there is an existing jar by the same name in the plugins folder  
### worlds
Default: worlds  
Type: string (relative folder)  
Description: The folder worlds are read/generated in  
## files
### permissions
Default: permissions.yml  
Type: string (file name)  
Description: The file name of your permissions file  
### commands
Default: commands.yml  
Type: string (file name)  
Description: The file name of your command aliases  
### help
Default: help.yml  
Type: string (file name)  
Description: The file name of your /help text file  
## advanced
### connection-throttle
Default: 4000  
Type: integer (milliseconds)  
Description: How long a player has to wait before joining again  
### idle-timeout
Default: 0  
Type: integer (seconds)  
Description: How long until an AFK player is kicked  
### warn-on-overload
Default: true  
Type: boolean  
Description: Console shows "[WARNING] Can't keep up! Did the system time change, or is the server overloaded?" messages when lagging  
### exact-login-location
Default: false  
Type: boolean  
Description: Ignores block collision fixing attempts  
### plugin-profiling
Default: false  
Type: boolean  
Description: Enables /timings  
### deprecated-verbose
Default: false  
Type: switch  
Description: default warns console of plugins using deprecated methods unless the author marks it as ok, true always warns console of plugins using deprecated methods, false never warns console of plugins using deprecated methods  
### compression-threshold
Default: 256  
Type: integer  
Description: The minimum packet size that will be compressed. -1 to disable compression, 0 to compress everything  
## extras
### query-enabled
Default: false  
### query-port
Default: 25614
### query-plugins
Default: true
### rcon-enabled
Default: false
### rcon-password
Default: glowstone
### rcon-port
Default: 25575
## world
### name
### seed
### level-type
### spawn-radius
### view-distance
### gen-structures
### gen-settings
### allow-nether
### allow-end
## game
### gamemode
### gamemode-force
### hardcore
### pvp
### max-build-height
### announce-achievements
### allow-flight
### command-blocks
### resource-pack
### snooper-enabled
## creatures
## enable
### monsters
### animals
### npcs
## limit
### monsters
### animals
### water
### ambient
## ticks
### monsters
### animal
## database
### driver
### url
### username
### password
### isolation