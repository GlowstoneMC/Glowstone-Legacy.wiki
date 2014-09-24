The `glowstone.yml` file allows you to edit your server settings. It can be found by default in the `config` directory in your server installation. 

# glowstone.yml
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
<table>
<tr><th>Key</th><th>Type</th><th>Default</th><th>Description</th></tr>
<tr><td>plugins</td><td>string</td><td>plugins</td><td>The plugins directory relative to server root.</td></tr>
<tr><td>update</td><td>string</td><td>update</td><td>The directory relative to 'plugins' to copy updates from on startup.</td></tr>
<tr><td>worlds</td><td>string</td><td>worlds</td><td>The world container relative to server root.</td>
</table>

## files
All files are relative to the config directory.
<table>
<tr><th>Key</th><th>Type</th><th>Default</th><th>Description</th></tr>
<tr><td>permissions</td><td>string</td><td>permissions.yml</td><td>The file to read custom permissions from.</td></tr>
<tr><td>commands</td><td>string</td><td>commands.yml</td><td>The file to read command aliases from.</td></tr>
<tr><td>help</td><td>string</td><td>help.yml</td><td>The file to read help topics from.</td></tr>
</table>
 
## advanced
<table>
<tr><th>Key</th><th>Type</th><th>Default</th><th>Description</th></tr>
<tr><td>connection-throttle</td><td>integer</td><td>4000</td><td>Time in milliseconds a client must wait before reconnecting.</td><tr>
<tr><td>idle-timeout</td><td>integer</td><td>0</td><td>How long until an AFK player is kicked (0 for never).</td></tr>
<tr><td>warn-on-overload</td><td>boolean</td><td>true</td><td>Whether to show warnings if the server is overloaded.</td></tr>
<tr><td>exact-login-location</td><td>boolean</td><td>false</td><td>Whether to skip fixing block collisions on player login.</td></tr>
<tr><td>plugin-profiling</td><td>boolean</td><td>false</td><td>Whether the /timings command is enabled.</td></tr>
<tr><td>deprecated-verbose</td><td>true, false, default</td><td>false</td><td>Whether to always, never, or only sometimes show deprecation warnings for plugins.</td></tr>
<tr><td>compression-threshold</td><td>integer</td><td>256</td><td>The minimum packet size to compress. -1 to disable, 0 to compress everything.</td></tr>
</table>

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