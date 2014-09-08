## Plugins
Keep in mind that any plugin using CraftBukkit (`org.bukkit.craftbukkit`) or Minecraft (`net.minecraft.server`) calls may not work, as these are not in Glowstone.
Glowstone should have compatibility with all plugins that only use Bukkit calls, although features may not be implemented in Glowstone, yet.

### Plugin Compatibility List
Feel free to list and add comments on compatibility of [Bukkit plugins](http://plugins.bukkit.org/).   
Please check the for **[open issues](https://github.com/SpaceManiac/Glowstone/issues)** and link or create as needed.

***
  
Key:  
**not working**  
_partially working_  
working  

***

* Essentials - Working
* **Skript** - Loads but does not work right  
Workaround: Use [Parchment instead](http://dev.bukkit.org/bukkit-plugins/parchment/).
* _GroupManager_ - Works with workaround, does not support prefixes  
Workaround: create a server.properties in the server root with 'level-name' set to your default world
* MultiverseCore - Working
* Parchment - Working
* WorldEdit - Working
* **AuthMe** - Crashes
* **WorldGuard** - Crashes
* **ChatGuard** - Crashes