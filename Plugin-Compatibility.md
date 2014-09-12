## Plugins
Keep in mind that any plugin using CraftBukkit (`org.bukkit.craftbukkit`) or Minecraft (`net.minecraft.server`) calls may not work, as these are not in Glowstone.
Glowstone should have compatibility with all plugins that only use Bukkit calls, although features may not be implemented in Glowstone, yet.

### Plugin Compatibility List
Feel free to list and add comments on compatibility of [Bukkit plugins](http://plugins.bukkit.org/).   
Please check the for **[open issues](https://github.com/SpaceManiac/Glowstone/issues)** and link or create as needed.

#### Working

* Essentials
* MultiverseCore
* Parchment
* WorldEdit
* LWC

#### Partially working

* GroupManager
  * **Problem:** Does not support prefixes and does not detect default world
  * **Workaround:** create a server.properties in the server root with 'level-name' set to your default world
  * **Developer:** (needs ticket!)

#### Not working

* Skript
  * **Problem:** Loads but does not work right 
  * **Workaround:** Use [Parchment instead](http://dev.bukkit.org/bukkit-plugins/parchment/).
  * **Developer:** (needs ticket!)
* AuthMe
  * **Problem:** Crashes 
  * **Workaround:** None
  * **Developer:** (needs ticket!)
* WorldGuard
  * **Problem:** Crashes 
  * **Workaround:** None
  * **Developer:** (needs ticket!)
* ChatGuard
  * **Problem:** Crashes 
  * **Workaround:** None
  * **Developer:** (needs ticket!)
* Any chat plugin
  * **Problem:** Fails silently
  * **Workaround:** None
  * **Developer:** Needs AsyncPlayerChatEvent - Bug: [#103](https://github.com/GlowstoneMC/Glowstone/issues/103). PR: [#107]  (https://github.com/GlowstoneMC/Glowstone/issues/107)
* VanishNoPacket
  * **Problem:** Fails silently
  * **Workaround:** None
  * **Developer:** Needs Visibility API - Bug: [#121](https://github.com/GlowstoneMC/Glowstone/issues/121)
* CoreProtect, SimpleSpawnLite, PlayTime
  * **Problem:** Library missing
  * **Workaround:** None
  * **Developer:** sqlite-jdbc or mysql-connector-java missing. Bug: [#143](https://github.com/GlowstoneMC/Glowstone/issues/143)
* Dynmap
  * **Problem:** CraftBukkit dependency
  * **Workaround:** None
  * **Developer:** (needs ticket!)
* ProtocolLib 
  * **Problem:** CraftBukkit dependency
  * **Workaround:** None
  * **Developer:** Bug: [#144](https://github.com/GlowstoneMC/Glowstone/issues/144)
