This page contains instructions on how to make plugins that depend on libraries such as sqlite, mysql, etc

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

Files:

* [log4j-core-2.0-rc2.jar](https://libraries.minecraft.net/org/apache/logging/log4j/log4j-core/2.0-rc2/log4j-core-2.0-rc2.jar)
* [log4j-api-2.0-rc2.jar](https://libraries.minecraft.net/org/apache/logging/log4j/log4j-api/2.0-rc2/log4j-api-2.0-rc2.jar)

Commandline:

```
java -cp glowstone.jar:log4j-core-2.0-rc2.jar:log4j-api-2.0-rc2.jar net.glowstone.GlowServer
```

**Warning**: Glowstone doesn't use log4j2 internally. Plugins that need log4j2 *may* break in subtle ways.

## sqlite-jdbc

Files: 

* [sqlite-jdbc-3.7.2.jar](http://repo1.maven.org/maven2/org/xerial/sqlite-jdbc/3.7.2/sqlite-jdbc-3.7.2.jar)

Commandline:

```
java -cp glowstone.jar:sqlite-jdbc-3.7.2.jar net.glowstone.GlowServer
```

## mysql-connector-java

Files:
* [mysql-connector-java-5.1.14.jar](http://repo1.maven.org/maven2/mysql/mysql-connector-java/5.1.14/mysql-connector-java-5.1.14.jar)

Commandline:

```
java -cp glowstone.jar:mysql-connector-java-5.1.14.jar net.glowstone.GlowServer
```