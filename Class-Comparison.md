This page documents what classes in Lightstone implement or will implement corresponding Bukkit interfaces. Only interfaces are listed, not enumerators or classes that do not require other implementation.

Probably a lot of package changing and class moving-around would be good to make the server's package tree correspond more closely with Bukkit's.

<table width="100%">
<tr><th width="40%">Bukkit Interface</th><th>Lightstone Class</th></tr>
<tr><th colspan="2">Package org.bukkit</th></tr>
<tr><td>BlockChangeDelegate</td><td></td></tr>
<tr><td>Chunk</td><td>net.lightstone.model.Chunk (unadapted)</td></tr>
<tr><td>Server</td><td></td>net.lightstone.Server (unadapted)</tr>
<tr><td>World</td><td>net.lightstone.world.World (unadapted)</td></tr>
<tr><th colspan="2">Package org.bukkit.block (unadapted)</th></tr>
<tr><td>Block</td><td></td></tr>
<tr><td>BlockState</td><td></td></tr>
<tr><td>Chest</td><td></td></tr>
<tr><td>ContainerBlock</td><td></td></tr>
<tr><td>CreatureSpawner</td><td></td></tr>
<tr><td>Dispenser</td><td></td></tr>
<tr><td>Furnace</td><td></td></tr>
<tr><td>NoteBlock</td><td></td></tr>
<tr><td>Sign</td><td></td></tr>
<tr><th colspan="2">Package org.bukkit.entity (unadapted)</th></tr>
<tr><td>Animals</td><td></td></tr>
<tr><td>Arrow</td><td></td></tr>
<tr><td>Boat</td><td></td></tr>
<tr><td>Chicken</td><td></td></tr>
<tr><td>Cow</td><td></td></tr>
<tr><td>Creature</td><td>net.lightstone.model.Mob (unadapted)</td></tr>
<tr><td>Creeper</td><td></td></tr>
<tr><td>Egg</td><td></td></tr>
<tr><td>Entity</td><td>net.lightstone.model.Entity (unadapted)</td></tr>
<tr><td>FallingSand</td><td></td></tr>
<tr><td>Fireball</td><td></td></tr>
<tr><td>Fish</td><td></td></tr>
<tr><td>Flying</td><td></td></tr>
<tr><td>Ghast</td><td></td></tr>
<tr><td>Giant</td><td></td></tr>
<tr><td>HumanEntity</td><td></td></tr>
<tr><td>Item</td><td>net.lightstone.model.ItemEntity (unadapted)</td></tr>
<tr><td>LivingEntity</td><td></td></tr>
<tr><td>Minecart</td><td></td></tr>
<tr><td>Monster</td><td></td></tr>
<tr><td>Painting</td><td></td></tr>
<tr><td>Pig</td><td></td></tr>
<tr><td>PigZombie</td><td></td></tr>
<tr><td>Player</td><td>net.lightstone.model.Player (unadapted)</td></tr>
<tr><td>PoweredMinecart</td><td></td></tr>
<tr><td>Sheep</td><td></td></tr>
<tr><td>Skeleton</td><td></td></tr>
<tr><td>Slime</td><td></td></tr>
<tr><td>Snowball</td><td></td></tr>
<tr><td>Spider</td><td></td></tr>
<tr><td>Squid</td><td></td></tr>
<tr><td>StorageMinecart</td><td></td></tr>
<tr><td>TNTPrimed</td><td></td></tr>
<tr><td>Vehicle</td><td></td></tr>
<tr><td>WaterMob</td><td></td></tr>
<tr><td>Zombie</td><td></td></tr>
<tr><th colspan="2">Package org.bukkit.inventory</th></tr>
<tr><td>Inventory</td><td></td></tr>
<tr><td>InventoryPlayer</td><td></td></tr>
<tr><td>ItemStack</td><td>net.lightstone.model.Item (unadapted)</td></tr>
<tr><td>Slot</td><td>net.lightstone.model.SlottedItem (unadapted)</td></tr>
<tr><th colspan="2">Package org.bukkit.scheduler</th></tr>
<tr><td>BukkitScheduler</td><td>net.lightstone.task.TaskScheduler (unadapted)</td></tr>
</table>