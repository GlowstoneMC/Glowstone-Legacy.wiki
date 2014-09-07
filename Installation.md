# Glowstone Installation:

Installing Glowstone is as easy as installing any other server software.

## Installation:
### Windows:

1. Install Java 7 or higher (java.com).
2. Download the latest build of [Glowstone](http://ci.chrisgward.com/job/Glowstone/lastBuild/).
3. Move the JAR to a new folder (dedicated to Glowstone).
4. Rename the JAR file to glowstone.jar
5. Create a new start script (start.bat) to launch the JAR.
<br /> 
`@echo off`
<br /> 
`java -Xms512M -Xmx1536M -XX:MaxPermSize=128M -jar glowstone.jar`
<br /> 
`pause`
6. Double click your start.bat file.