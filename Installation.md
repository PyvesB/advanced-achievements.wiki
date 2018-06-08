### General procedure

Setting up the plugin is pretty straightforward and does not require any specific knowledge. It is recommended to do this procedure on a test server first, or on your personal computer, and then upload the configuration files on your main servers. This will prevent users from getting achievements while you're still setting the plugin up.

* Download Advanced Achievements from [Bukkit](https://dev.bukkit.org/projects/advanced-achievements) or [Spigot](https://www.spigotmc.org/resources/authors/darkpyves.51327/), put the plugin in your _plugins_ folder and restart the server. 
* Edit the generated *config.yml* (default [here](https://github.com/PyvesB/AdvancedAchievements/blob/master/advanced-achievements-plugin/src/main/resources/config.yml)), *gui.yml* (default [here](https://github.com/PyvesB/AdvancedAchievements/blob/master/advanced-achievements-plugin/src/main/resources/gui.yml)) and lang.yml (many translations available [here](https://github.com/PyvesB/AdvancedAchievements/tree/master/advanced-achievements-plugin/src/main/resources)). Please do read the comments in the header of each configuration file, as well as the other pages of this Wiki. Tune the plugin as you wish and be creative when adding achievements!
* Make sure your YAML syntax is right by pasting your configuration files [here](http://yaml-online-parser.appspot.com/).
* To use the `PetMasterGive` and `PetMasterReceive` achievement categories, you must download the [Pet Master](https://github.com/PyvesB/PetMaster) plugin and put it in your _plugins_ folder. You can also choose to disable these two categories by adding them to the `DisabledCategories` list.
* If you have [BungeeTabListPlus](https://www.spigotmc.org/resources/bungeetablistplus.313/) installed on your server, you can use the `achievement_count` placeholder in your tab list. If you have [PlaceholderAPI](https://www.spigotmc.org/resources/placeholderapi.6245/), you can use all the placeholders listed [here](https://github.com/PyvesB/AdvancedAchievements/wiki/Placeholders).
* Configure permissions if you want to change default behaviour of Advanced Achievements.
* Restart the server. You're done setting up the plugin!
* If running Minecraft 1.12, you can run the _/aach generate_ command to generate a Minecraft advancement for every achievement you have defined! On older versions of Minecraft, you may see a few warnings in your server's logs when the plugin is loaded. Read the messages, Advanced Achievements will guide you through which configuration items you should tune!

***

### Using PostgreSQL

Setting up SQLite or MySQL is straightforward as the libraries are included with Bukkit/Spigot, but PostgreSQL is a bit more tricky. Please bear in mind that only PostgreSQL 9.5 or more recent versions are supported.

*  Download the latest JDBC driver from [this page](https://jdbc.postgresql.org/download.html). Select JDBC42 if you are running Java 8, JDBC41 if you are running Java 7.
* Place the _jar_ file on your server, for instance in the lib folder of Bukkit/Spigot.
* You now have to make sure that the driver is loaded when the server is launched. Include something similar to the following in your server's start script:
`java -cp craftbukkit.jar;lib/postgresql.jar org.bukkit.craftbukkit.Main`
* Include the login information about your PostgreSQL database in the plugin's _config.yml_ file and restart your server.

