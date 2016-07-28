## Installing the plugin for the first time

Setting up the plugin is pretty straightforward. We recommend doing this procedure on a test server first (or on your personal computer) and then upload the files generated on your main servers, to prevent users from getting achievements while you're still setting the plugin up.

* Put Advanced Achievements in your _plugins_ folder and reload/restart the server.
* Edit the generated config.yml file (you can find the default [here](https://github.com/PyvesB/AdvancedAchievements/blob/master/src/main/resources/config.yml)), tune the plugin as you wish and create your achievements! Please do read the comments in the header of the configuration file, and the other pages of the wiki.
* Configure permissions if you want to change default behaviour and optionally edit lang.yml file. A bunch of more or less complete translations for 9 different languages can be found [here](https://github.com/PyvesB/AdvancedAchievements/tree/master/src/main/resources).
* Reload/restart the server another time. You're done setting up Advanced Achievements!

## Using PostgreSQL

Setting up SQLite or MySQL is straightforward as the libraries are included with Bukkit/Spigot, but PostgreSQL is a bit more tricky:

*  Download the latest JDBC driver from [this page](https://jdbc.postgresql.org/download.html). Select JDBC42 if you are running Java 8, JDBC41 if you are running Java 7.
* Place the .jar on your server, for instance in the lib folder of Bukkit/Spigot.
* We now have to make sure that the driver is loaded when the server is launched. Include something similar to the following in your server's start script:

`java -cp craftbukkit.jar;lib/postgresql.jar org.bukkit.craftbukkit.Main`
* Include the information about your PostgreSQL database in the plugin's config file and restart your server.