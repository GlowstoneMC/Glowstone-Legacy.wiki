Keep in mind that any plugin using CraftBukkit (`org.bukkit.craftbukkit`) or Minecraft (`net.minecraft.server`) calls may not work, as these are not in Glowstone.
Glowstone should have compatibility with all plugins that only use Bukkit calls, although features may not be implemented in Glowstone, yet.

Feel free to list and add comments on compatibility of [Bukkit plugins](http://plugins.bukkit.org/).   
Please check the for [open issues](https://github.com/SpaceManiac/Glowstone/issues) and link or [create](https://github.com/GlowstoneMC/Glowstone/wiki/Opening-Tickets) as needed.

# Working

* Essentials
* MultiverseCore
* Parchment
* WorldEdit
* LWC
* CraftIRC
* Herochat
* AnHeroBridge
* Vault
* ChatGuard
* NoSwear
* PermissionsEx

# Partially working

* GroupManager
  * **Problem:** Does not support prefixes and does not detect default world
  * **Developer:** (needs ticket!)
  * **Problem:** Does not detect default world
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
  * **Problem:** Some events may not logged. Container transactions (chests) and sign editing are missing. Main ones seem to work: block break, place, chat/commands.
  * **Workaround:** Needs sqlite-jdbc, see [[Library Management]]
  * **Developer:** (no specific bugs filed yet)
* FirstJoinPlus
  * **Problem:** Potion effects don't work
  * **Developer:**  [#295](https://github.com/GlowstoneMC/Glowstone/issues/295)
  * **Problem:** Fireworks don't work
  * **Developer:** [#139](https://github.com/GlowstoneMC/Glowstone/issues/139)
* AuthMe
  * **Problem:** ForceSingleSession setting will prevent all users from logging in
  * **Workaround:** Disable that setting.
  * **Developer:** [#296](https://github.com/GlowstoneMC/Glowstone/issues/296)
  * **Problem:** Does not block player movement before login
  * **Developer:** [#222](https://github.com/GlowstoneMC/Glowstone/issues/222)

# Not working

* Skript
  * **Problem:** Loads but does not work right 
  * **Workaround:** Use [Parchment](http://dev.bukkit.org/bukkit-plugins/parchment/) instead
  * **Developer:** (needs ticket!)
* WorldGuard
  * **Problem:** Throws exceptions on every right click
  * **Developer:** [#265](https://github.com/GlowstoneMC/Glowstone/issues/265)
* VanishNoPacket
  * **Problem:** Fails silently
  * **Developer:** Needs Visibility API - Bug: [#121](https://github.com/GlowstoneMC/Glowstone/issues/121)
* ScoreboardStats
  * **Problem:** Needs scoreboard API
  * **Developer:** [#81](https://github.com/GlowstoneMC/Glowstone/issues/81)
* TNTSweeper v1.0b
  * **Problem:** ???
  * **Developer:** [#310](https://github.com/GlowstoneMC/Glowstone/issues/310) [#311](https://github.com/GlowstoneMC/Glowstone/issues/311)

## Not working due to missing dependencies

See [[Library Management]] on how to make these plugins work. Bug [#143](https://github.com/GlowstoneMC/Glowstone/issues/143)

* CoreProtect (sqlite-jdbc)
* SimpleSpawnLite (sqlite-jdbc)
* PlayTime (sqlite-jdbc)
* ChestShop (log4j)
* NPlugins suite (log4j) (See [NP-230](http://jira.ribesg.fr/browse/NP-230))
* ScoreboardStats (sqlite-jdbc)

## Plugins that require craftbukkit / net.minecraft.server

* Dynmap
  * Is being updated to support Glowstone, see commits [551f35](https://github.com/webbukkit/dynmap/commit/551f35f3f90038612393b387f26efb1cafd0373f) and [ac0f75](https://github.com/webbukkit/dynmap/commit/ac0f756faede7b105cd19f22b01ece7d1accada3)
* ProtocolLib - Bug [#144](https://github.com/GlowstoneMC/Glowstone/issues/144)
* OpenInv
* Factions
* EchoPet