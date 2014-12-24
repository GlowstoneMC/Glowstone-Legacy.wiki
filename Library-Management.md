This page contains instructions on how to use plugins that depend on external libraries.

**Note: Glowstone now includes the MySQL and Sqlite libraries with no additional configuration.**

The 'right' method to handle libraries has not been decided yet, see issue [#143](https://github.com/GlowstoneMC/Glowstone/issues/143) for more details. The instructions here are considered a workaround (this may change in the future).

Basically, you need to add jars to the classpath. The general format for this is:

```
java -cp glowstone.jar:library1.jar:library2.jar net.glowstone.GlowServer
```

**On Windows**, use `;` instead of `:` to separate file names.

```
java -cp glowstone.jar;library1.jar;library2.jar net.glowstone.GlowServer
```

Where "glowstone.jar" is what would be in the -jar parameter before, and library1.jar / library2.jar are two optional libraries. You can add as many libraries as you want, just separate their names with colons or semicolons (depends on the system). 

## log4j2

Some plugins make use of Log4j, a logging framework used by CraftBukkit since Minecraft 1.7. Glowstone does not use Log4j, so plugins expecting it to exist may fail. As a workaround, the Log4j jars can be included to allow the plugins to load, but no log filtering (such as filtering passwords) or other functionality that is performed through Log4j will have any effect.

Files:

* [log4j-core-2.0-rc2.jar](https://libraries.minecraft.net/org/apache/logging/log4j/log4j-core/2.0-rc2/log4j-core-2.0-rc2.jar)
* [log4j-api-2.0-rc2.jar](https://libraries.minecraft.net/org/apache/logging/log4j/log4j-api/2.0-rc2/log4j-api-2.0-rc2.jar)

Start Script:

```
java -cp glowstone.jar:log4j-core-2.0-rc2.jar:log4j-api-2.0-rc2.jar net.glowstone.GlowServer
```
