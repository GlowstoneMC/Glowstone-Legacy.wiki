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
<tr><td>snooper-enabled</td><td>boolean</td><td>false</td><td>Whether Minecraft stats reporting is enabled. Currently not implemented.</td></tr>
</table>

## game
Used to configure gameplay settings.
<table>
<tr><th>Key</th><th>Type</th><th>Default</th><th>Description</th></tr>
<tr><td>gamemode</td><td>string</td><td>SURIVAL</td><td>The default gamemode, one of SURVIVAL, CREATIVE, or ADVENTURE.</td></tr>
<tr><td>gamemode-force</td><td>boolean</td><td>false</td><td>Whether players are forced to the default gamemode on join.</td></tr>
<tr><td>difficulty</td><td>string</td><td>NORMAL</td><td>The difficulty, one of PEACEFUL, EASY, NORMAL, or HARD.</td></tr>
<tr><td>hardcore</td><td>boolean</td><td>false</td><td>Whether hardcore mode (ban on death) is enabled.</td></tr>
<tr><td>pvp</td><td>boolean</td><td>true</td><td>Whether player vs. player mode is enabled.</td></tr>
<tr><td>max-build-height</td><td>integer</td><td>256</td><td>The maximum height at which players may build.</td></tr>
<tr><td>announce-achievements</td><td>boolean</td><td>true</td><td>Whether achievements are announced in the chat.</td></tr>
<tr><td>allow-flight</td><td>boolean</td><td>false</td><td>Whether flight prevention is disabled. Currently not implemented.</td></tr>
<tr><td>command-blocks</td><td>boolean</td><td>false</td><td>Whether command blocks are enabled. Currently not implemented.</td></tr>
<tr><td>resource-pack</td><td>string</td><td></td><td>The URL of the resource pack to send to clients by default.</tr></td>
</table>

## world
Used to choose how the default worlds are configured. For advanced world configuration, a plugin such as Multiverse may be appropriate.
<table>
<tr><th>Key</th><th>Type</th><th>Default</th><th>Description</th></tr>
<tr><td>name</td><td>string</td><td>world</td><td>The name of the main world.</td></tr>
<tr><td>seed</td><td>string</td><td></td><td>The seed to use for the main world, or blank for random.</td></tr>
<tr><td>level-type</td><td>string</td><td>DEFAULT</td><td>The world type to use for the main world, one of DEFAULT, FLAT, DEFAULT_1_1, LARGEBIOMES, or AMPLIFIED.</td></tr>
<tr><td>spawn-radius</td><td>integer</td><td>16</td><td>The radius around a world's spawn point to protect from damage, or 0 to disable.</td></tr>
<tr><td>view-distance</td><td>integer</td><td>8</td><td>The radius of the area of chunks to send to players.</td></tr>
<tr><td>gen-structures</td><td>boolean</td><td>true</td><td>Whether structures (villages, strongholds, etc.) are generated.</td></tr>
<tr><td>gen-settings</td><td>string</td><td></td><td>The settings string for the main world's generator.</td></tr>
<tr><td>allow-nether</td><td>boolean</td><td>true</td><td>Whether a Nether is created by default.</td></tr>
<tr><td>allow-end</td><td>boolean</td><td>true</td><td>Whether an End is created by default.</td></tr>
<tr><td>keep-spawn-loaded</td><td>boolean</td><td>true</td><td>Whether chunks around world spawns are kept loaded by default.</td></tr>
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
Advanced server configuration options.
<table>
<tr><th>Key</th><th>Type</th><th>Default</th><th>Description</th></tr>
<tr><td>connection-throttle</td><td>integer</td><td>4000</td><td>Time in milliseconds a client must wait before reconnecting.</td><tr>
<tr><td>idle-timeout</td><td>integer</td><td>0</td><td>How long until an AFK player is kicked (0 for never).</td></tr>
<tr><td>warn-on-overload</td><td>boolean</td><td>true</td><td>Whether to show warnings if the server is overloaded.</td></tr>
<tr><td>exact-login-location</td><td>boolean</td><td>false</td><td>Whether to skip fixing block collisions on player login.</td></tr>
<tr><td>plugin-profiling</td><td>boolean</td><td>false</td><td>Whether the /timings command is enabled.</td></tr>
<tr><td>deprecated-verbose</td><td>true, false, default</td><td>false</td><td>Whether to always, never, or only sometimes show deprecation warnings for plugins.</td></tr>
<tr><td>compression-threshold</td><td>integer</td><td>256</td><td>The minimum packet size to compress. -1 to disable, 0 to compress everything.</td></tr>
<tr><td>proxy-support</td><td>boolean</td><td>false</td><td>Whether proxy (e.g. BungeeCord) support is enabled, granting access to the real IP and UUID of proxied players. Requires the proxy to be configured correctly.</tr></td>
</table>

## extras
Extra services which Glowstone can optionally provide.
<table>
<tr><th>Key</th><th>Type</th><th>Default</th><th>Description</th></tr>
<tr><td>query-enabled</td><td>boolean</td><td>false</td><td>Whether the <a href="http://wiki.vg/Query">query</a> server is enabled.</td></tr>
<tr><td>query-port</td><td>integer</td><td>25614</td><td>The port the query server runs on.</td></tr>
<tr><td>query-plugins</td><td>boolean</td><td>true</td><td>Whether the query response includes plugin info.</td></tr>
<tr><td>rcon-enabled</td><td>boolean</td><td>false</td><td>Whether the <a href="http://wiki.vg/Rcon">rcon</a> server is enabled.</td></tr>
<tr><td>rcon-password</td><td>string</td><td>glowstone</td><td>The rcon password.</td></tr>
<tr><td>rcon-port</td><td>integer</td><td>25575</td><td>The port the rcon server runs on.</td></tr>
<tr><td>rcon-colors</td><td>boolean</td><td>true</td><td>Whether the server should send color-codes to the rcon client.</td></tr>
</table>

## creatures
Used to control mob spawn limits. Currently not implemented.

## database
Used to control the database engine used by some plugins. See [[Library Management]] to enable MySQL/Sqlite.