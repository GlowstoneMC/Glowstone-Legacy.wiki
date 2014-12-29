# Glowstone Installation

Installing Glowstone is as easy as installing any other server software.
If you drop it in your current server folder, it will automatically migrate most settings to Glowstone.

![dev note](http://i.turt2live.com/HeXm.png)

## Installation
### Windows

1. Install Java 7 or higher if you don't have it already from [here](https://www.java.com/en/download/). (verify Java is installed by running 'java -version' (without the quotes) in the Command Prompt.)
2. Download the latest build of [Glowstone](http://www.glowstone.net/downloads/).
3. Move the JAR file to your Glowstone folder.
4. Rename the JAR file to glowstone.jar
5. Using a text editor like Notepad, create a new start script (start.bat) to launch the JAR:  

    ```batch
    @echo off  
    java -Xmx1536M -XX:MaxPermSize=128M -jar glowstone.jar -o true
    PAUSE
    ```

6. Double click the start.bat file.

### Linux

1. Install Java 7 or higher if you don't have it already ([Ubuntu/apt-get](https://help.ubuntu.com/community/Java), [CentOS/yum](http://stackoverflow.com/a/20901970), [Arch/pacman](https://wiki.archlinux.org/index.php/Java)). (verify Java is installed by running 'java -version' (without the quotes) in the Terminal.)
2. Download the latest build of [Glowstone](http://www.glowstone.net/downloads/).
3. Move the JAR file to your Glowstone folder.
4. Rename the JAR file to glowstone.jar
5. Using a text editor like gedit, nano, vim, or emacs, create a new start script (start.sh) to launch the JAR:

    ```bash
    #!/bin/sh  
    BINDIR=$(dirname "$(readlink -fn "$0")")  
    cd "$BINDIR"  
    java -Xmx1536M -XX:MaxPermSize=128M -jar glowstone.jar -o true
    ```
6. Open terminal, go to your Glowstone folder and enter this command to give the script execute permissions:

    ```bash
    chmod +x start.sh
    ``` 
7. Enter this command in the terminal to start the server:

    ```bash
    ./start.sh
    ```

### Mac OSX
**Video Instructions: https://www.youtube.com/watch?v=eriTkJiYsYg**

1. Install Java 7 or higher if you don't have it already from [here](https://www.java.com/en/download/). (verify Java is installed by running 'java -version' (without the quotes) in the Terminal.)

>IMPORTANT: Java 7 may not be automatically used in Terminal, follow [these steps](https://gist.github.com/johan/10590467) to check/fix this.

2. Download the latest build of [Glowstone](http://www.glowstone.net/downloads/).
3. Move the JAR file to your Glowstone folder.
4. Rename the JAR file to glowstone.jar
5. Using a text editor like TextEdit, create a new start script (start.command) to launch the JAR:

    ```bash
    #!/bin/bash  
    cd "$( dirname "$0" )"  
    java -Xmx1536M -XX:MaxPermSize=128M -jar glowstone.jar -o true
    ```

6. Open terminal and **type** (not enter) this command to give the script execute permissions:

    ```bash
    chmod a+x
    ```

7. Drag start.command into the Terminal window. Confirm there is a space between chmod a+x and the start.command path.
8. Double click the start.command file to start the server.

## After thoughts
If you can't access your server from your IP, make sure you have port forwarded or used a UPnP port mapper to allow incoming connections to your server.  
For server issues, [create an issue](https://github.com/GlowstoneMC/Glowstone/wiki/Opening-Tickets) on Github.  
If you have any trouble setting up, we would be happy to help you on the [forums](https://forums.glowstone.net/).

By default, all configuration files are in the config folder of your Glowstone directory.

## Plugins
Most [Bukkit plugins](http://dev.bukkit.org/bukkit-plugins/) will work on Glowstone. Only plugins that use CraftBukkit or Minecraft code will not work, unless they are designed to fail gracefully. [Read more](https://github.com/GlowstoneMC/Glowstone/wiki/Plugin-Compatibility).