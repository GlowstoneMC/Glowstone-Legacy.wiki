Keep in mind that any plugin using CraftBukkit (`org.bukkit.craftbukkit`) or Minecraft (`net.minecraft.server`) calls may not work, as these are not in Glowstone.
Glowstone should have compatibility with all plugins that only use Bukkit calls, although features may not be implemented in Glowstone, yet.

Feel free to list and add comments on compatibility of [Bukkit plugins](http://plugins.bukkit.org/).   
Please check the for **[open issues](https://github.com/SpaceManiac/Glowstone/issues)** and link or create as needed.

# Working

* Essentials
* MultiverseCore
* Parchment
* WorldEdit
* LWC

# Should Work - Not Tested

* Any chat plugin
  * **Problem:** Fails silently
  * **Developer:** Needs AsyncPlayerChatEvent - Bug: [#103](https://github.com/GlowstoneMC/Glowstone/issues/103). PR: [#107]  (https://github.com/GlowstoneMC/Glowstone/issues/107) 
  * **Resolved:** The issues have now been closed. They should work if only the AsyncPlayerChatEvent was what was holding them back. 

* ScoreboardStats
  * **Problem:** Exception at startup (`Cannot parse version String '1.8-28-g73e8496-dev'`)
  * **Developer:** [Reported bug to ScoreboardStats](https://github.com/games647/ScoreboardStats/issues/32)
  * **Resolved:** [a01a3a6](https://github.com/games647/ScoreboardStats/commit/a01a3a6424ed54c3a06de9924583bc5c82988d32)
 
# Partially working

* GroupManager
  * **Problem:** Does not support prefixes and does not detect default world
  * **Workaround:** create a server.properties in the server root with 'level-name' set to your default world
  * **Developer:** (needs ticket!)
* CommandHelper
  * **Problem:** Lots of API calls fail due to API incompleteness.
  * **Developer:** (needs ticket!)
* ClearLagg
  * **Problem:** `/lagg area <radius>` says `Thats not an integer`. Everything else *seems* to work 
  * **Developer:** Bug: [#261](https://github.com/GlowstoneMC/Glowstone/issues/261)
* SkyWars
  * **Problem:** Items with enchantments can't be used in kits
  * **Workaround:** Don't use items with enchantments in kits.
  * **Developer:** `org.bukkit.enchantments.Enchantment.getByName(String)` always returns null. Bug: [#262](https://github.com/GlowstoneMC/Glowstone/issues/262)
  * **Problem:** If the server stops when there are games running, people aren't teleported back
  * **Workaround:** Cancel all games before stopping server
  * **Developer:** PlayerQuitEvents aren't called when shutting down. (needs ticket!)
* CoreProtect
  * Needs sqlite-jdbc, see [[Library Management]]
  * **Problem:** Some events are not logged.
  * **Workaround:** Don't use glowstone in your production server.
  * **Developer:** Bugs [#271](https://github.com/GlowstoneMC/Glowstone/issues/271), [#273]
(https://github.com/GlowstoneMC/Glowstone/issues/273), [#103](https://github.com/GlowstoneMC/Glowstone/issues/103)
  * **Update:** Issue [#103](https://github.com/GlowstoneMC/Glowstone/issues/103) has now been closed. The other 2 issues will probably however stop it from working.

# Not working

* Skript
  * **Problem:** Loads but does not work right 
  * **Workaround:** Use [Parchment instead](http://dev.bukkit.org/bukkit-plugins/parchment/).
  * **Developer:** (needs ticket!)
* AuthMe
  * **Problem:** ??? 
  * **Developer:** (needs ticket!)
* WorldGuard
  * **Problem:** Throws exceptions on every right click
  * **Developer:** [#265](https://github.com/GlowstoneMC/Glowstone/issues/265)
* ChatGuard
  * **Problem:** ???
  * **Developer:** (needs ticket!)

* VanishNoPacket
  * **Problem:** Fails silently
  * **Developer:** Needs Visibility API - Bug: [#121](https://github.com/GlowstoneMC/Glowstone/issues/121)


## Not working due to missing dependencies

See [[Library Management]] on how to make these plugins work. Bug: [#143](https://github.com/GlowstoneMC/Glowstone/issues/143)

* CoreProtect (sqlite-jdbc)
* SimpleSpawnLite (sqlite-jdbc)
* PlayTime (sqlite-jdbc)
* ChestShop (log4j)
* NPlugins suite (log4j) (See [NP-230](http://jira.ribesg.fr/browse/NP-230))

## Plugins that require craftbukkit / net.minecraft.server

* Dynmap
  * Is being updated to support Glowstone, see commits [551f35](https://github.com/webbukkit/dynmap/commit/551f35f3f90038612393b387f26efb1cafd0373f) and [ac0f75](https://github.com/webbukkit/dynmap/commit/ac0f756faede7b105cd19f22b01ece7d1accada3)
* ProtocolLib (Bug [#144](https://github.com/GlowstoneMC/Glowstone/issues/144))
* OpenInv
* Factions
* EchoPet