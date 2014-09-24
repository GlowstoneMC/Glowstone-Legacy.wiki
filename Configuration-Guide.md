The `glowstone.yml` file allows you to edit your server settings. It can be found by default in the `config` directory in your server installation. 

# Guide
## server
<table>
<tr><th>Key</th><th>Type</th><th>Default</th><th>Description</th></tr>
<tr><td>ip</td><td>string</td><td></td><td>Which interface the server should listen on, usually blank.</td></tr>
<tr><td>port</td><td>integer</td><td>25565</td><td>The port the server should listen on.</td></tr>
<tr><td>name</td><td>string</td><td>Glowstone Server</td><td>The server's name, used in queries.</td></tr>
<tr><td>log-file</td><td>string</td><td>logs/log-%D.txt</td><td>Where the log is stored relative to the server folder.</td></tr>
<tr><td>online-mode</td><td>boolean</td><td>true</td><td>Whether connecting players are authenticated. Only disable this if you know what you are doing.</td></tr>
<tr><td>max-players</td><td>integer</td><td>20</td><td>The maximum number of players on the server.</td></tr>
<tr><td>whitelisted</td><td>boolean</td><td>false</td><td>Whether the whitelist is enabled.</td></tr>
<tr><td>motd</td><td>string</td><td>Glowstone Server</td><td>The message shown in the server list.</td></tr>
<tr><td>shutdown-message</td><td>string</td><td>Server shutting down.</td><td>The message used to kick players when the server stops.</td></tr>
<tr><td>use-jline</td><td>boolean</td><td>true</td><td>Whether the fancy console is enabled. Disable if you're having console problems.</td></tr>
</table>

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