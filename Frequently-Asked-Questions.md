This is a list of questions that come up a lot. We hope to be able to provide answers to these oft-asked questions here. If you feel that we're missing a question, you can comment on [ticket #560](https://github.com/GlowstoneMC/Glowstone/issues/560).

## Startup errors

##### Failed to bind to address. Maybe it is already in use?

```
22:24:15 [SEVERE] Error during server startup.
java.lang.RuntimeException: Failed to bind to address. Maybe it is already in use?
        at net.glowstone.GlowServer.bind(GlowServer.java:438)
        at net.glowstone.GlowServer.main(GlowServer.java:93)
```

This error means that you've already got a server running on the port that you've configured. When starting the server, please make sure you do so by following the methods in [the installation instructions](), instead of double-clicking the JAR. If you do double-click the JAR, the server will start up, but you won't have any console, so you'll have to kill it using the [task manager](http://i.imgur.com/qWU4qVg.png) or whatever process management tools are relevant to your system.

* If you're converting from Bukkit, make sure you've stopped the old Bukkit server, if you plan to use the same port.
* Make sure you're not running more than one copy of Glowstone on the same port.
* If you're sure the above two points are dealt with, you may check that you have no extra Java processes running.
    * If you're on Windows, you should use the Task Manager's process list. On Windows 8, this will look something like [this](http://i.imgur.com/qWU4qVg.png).
    * Please note that terminating all of your Java processes will close any Java applications you have running - including Minecraft and other running Minecraft servers.
* If this still isn't working, please check whether you have an `ip` set in the `server` section of your `config/glowstone.yml` file.
    * If you do, please consider that most people will not need this entry - it's only useful for people running large servers with multiple network cards. In the majority of cases, you can simply remove this line from your file.
    * If you're convinced that you need it, it should contain only an IP address - usually of the form `a.b.c.d`, from `0.0.0.0` up to `255.255.255.255` for IPv4.

##### Unsupported major.minor version

```
Exception in thread "main" java.lang.UnsupportedClassVersionError: net/glowstone/GlowServer : Unsupported major.minor version 51.0
```

This error means that you're running a Java version older than Java 7, and you'll need to update. On Windows and Linux, this should be fairly self-explanatory, but Mac OSX users may find that they've already upgraded Java. If you use Mac OSX, then you should follow [this excellent guide](https://gist.github.com/johan/10590467).

##### java.lang.ClassNotFoundException: net.minecraft.server or org.bukkit.craftbukkit

```
17:25:12 [SEVERE] Could not load 'plugins/MassiveCore.jar' in folder 'plugins'
org.bukkit.plugin.InvalidPluginException: java.lang.NoClassDefFoundError: net/minecraft/server/v1_7_R4/PlayerInventory
        at org.bukkit.plugin.java.JavaPluginLoader.loadPlugin(JavaPluginLoader.java:131)
        at org.bukkit.plugin.SimplePluginManager.loadPlugin(SimplePluginManager.java:328)
        at org.bukkit.plugin.SimplePluginManager.loadPlugins(SimplePluginManager.java:251)
        at net.glowstone.GlowServer.loadPlugins(GlowServer.java:561)
        at net.glowstone.GlowServer.start(GlowServer.java:383)
        at net.glowstone.GlowServer.main(GlowServer.java:91)
Caused by: java.lang.NoClassDefFoundError: net/minecraft/server/v1_7_R4/PlayerInventory
        at com.massivecraft.massivecore.MassiveCore.getMassiveCoreGsonBuilder(MassiveCore.java:85)
        at com.massivecraft.massivecore.MassiveCore.<clinit>(MassiveCore.java:70)
        at java.lang.Class.forName0(Native Method)
        at java.lang.Class.forName(Class.java:270)
        at org.bukkit.plugin.java.PluginClassLoader.<init>(PluginClassLoader.java:40)
        at org.bukkit.plugin.java.JavaPluginLoader.loadPlugin(JavaPluginLoader.java:127)
        ... 5 more
Caused by: java.lang.ClassNotFoundException: net.minecraft.server.v1_7_R4.PlayerInventory
        at org.bukkit.plugin.java.PluginClassLoader.findClass(PluginClassLoader.java:67)
        at org.bukkit.plugin.java.PluginClassLoader.findClass(PluginClassLoader.java:62)
        at java.lang.ClassLoader.loadClass(ClassLoader.java:425)
        at java.lang.ClassLoader.loadClass(ClassLoader.java:358)
        ... 11 more
```

This error is caused by plugins whose developers refused or were unable to use pure Bukkit classes when writing their plugins, and instead used CraftBukkit or internal Minecraft classes to achieve the functionality they needed.

These plugins are often called "impure" plugins, and aren't technically Bukkit plugins at all. They will not work with Glowstone. You will have to ask the developer of the plugin to add Glowstone support, or fix the plugin yourself, if you're able to.

You can find more information on the supported plugins [at this wiki page](https://github.com/GlowstoneMC/Glowstone/wiki/Plugin-Compatibility).

## Bugs & features

##### World generation is [broken!](http://i.turt2live.com/4EZH.jpg)

![Standard Glowstone world generation screenshot](http://i.imgur.com/7BDPJWC.png)

Glowstone is a completely custom server software - that means that it does not use any of the Minecraft code. Craftbukkit (commonly known as Bukkit) heavily used internal Minecraft code for a lot of the things that it does, and this includes world generation.

As Glowstone doesn't, and can't, use the relevant Minecraft code, it does not generate worlds in the same way. As of now (20th November 2014), the default Glowstone world generator is a very simple one that was implemented as a test.

You should be able to use any pure custom world generation plugin that supports Bukkit. As ever, you can get an idea of the plugins that are compatible [at this wiki page](https://github.com/GlowstoneMC/Glowstone/wiki/Plugin-Compatibility).

There are currently ongoing efforts to bring a better default world generator to Glowstone. You can check in on these at [ticket #471](https://github.com/GlowstoneMC/Glowstone/pull/471).

##### [Insert feature here] doesn't work!

Glowstone is a completely custom server  software - that means that it does not use any of the Minecraft code. Craftbukkit (commonly known as Bukkit) heavily used internal Minecraft code for a lot of the things that it does.

As Glowstone doesn't, and can't, use the relevant Minecraft code for anything it implements, all of the features you'd expect from a Minecraft server must be rewritten from scratch.

As a result, Glowstone development is a little slow for some people's tastes, and leaves many new users somewhat confused. While we are working to be a complete Minecraft server replacement, these things take time, and so we encourage you to check out [this wiki page about current features](https://github.com/GlowstoneMC/Glowstone/wiki/Current-Features).