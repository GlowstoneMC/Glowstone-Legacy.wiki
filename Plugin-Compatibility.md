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

#### Partially working

* GroupManager
  * Works with workaround
  * Workaround: create a server.properties in the server root with 'level-name' set to your default world
  * Does not support prefixes **(Needs ticket!)**

#### Not working

* Skript
  * Loads but does not work right **(Needs ticket!)**
  * Workaround: Use [Parchment instead](http://dev.bukkit.org/bukkit-plugins/parchment/).
* AuthMe - Crashes **(Needs ticket!)**
* WorldGuard - Crashes **(Needs ticket!)**
* ChatGuard - Crashes **(Needs ticket!)**
* Any chat plugin - Fails silently. Needs AsyncPlayerChatEvent - Bug: [#103](https://github.com/GlowstoneMC/Glowstone/issues/103). PR: [#107](https://github.com/GlowstoneMC/Glowstone/issues/107)
* VanishNoPacket - Fails silently. Needs Visibility API - Bug: [#121](https://github.com/GlowstoneMC/Glowstone/issues/121)

#### Plugins requiring libraries not included

Such as sqlite-jdbc or mysql-connector-java

Bug: [#143](https://github.com/GlowstoneMC/Glowstone/issues/143)

* CoreProtect
* SimpleSpawnLite
* PlayTime

## Not working due to CraftBukkit requirement

* Dynmap
* ProtocolLib (See [#144](https://github.com/GlowstoneMC/Glowstone/issues/144))
