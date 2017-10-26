_Please read carefully before requesting help or complaining about any issues. Also ensure that you are using the latest version of the plugin, that you have read the other parts of the documentation, that you have correctly set the permissions and that you have fully restarted your server._

***

### General questions about the configuration

#### 1. Name, DisplayName, Goal and Message, what's all this about?

* `Name`: used by the database, and when you use the _/aach delete_ and _/aach check_ commands. Once set for an achievement, `Name` should never be changed. This parameter is compulsory and must be uniquely defined in the configuration.
* `DisplayName`: used in books, in the list GUI and when receiving an achievement. If not found, `Name` will be used.
* `Message`: used in books, in the list GUI and when receiving an achievement. This parameter is compulsory, and stored in the database when a player receives an achievement.
* `Goal`: used in the list GUI when the achievement is not yet received, and in advancement descriptions. If not found, `Message` will be used.

#### 2. How can I hide a category in /aach list GUI?

Simply set its name to "" in _lang.yml_. This will not disable the achievement at a global level.

***

### Issues

#### 3. Why do the items I specify for the achievements or rewards not work?

Item IDs are not supported, as they are deprecated and will likely be deleted from a future Minecraft version. Make sure you are using the Material names from [this page](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/Material.html). Please specify the names fully in lower-case. Metadata information is supported for the `Places`, `Crafts` and `Breaks` achievements; for instance `sand:1` is red sand.

#### 4. I have changed the Name parameter of an achievement, why do players who had previously received it no longer have it?

As only the names in _config.yml_ have changed, but not the ones in the database, you would have to also update the values in the database. More generally, you should only change `DisplayName`, `Message` and `Goal`, but not `Name`.

#### 5. Why isn't MySQL/PostgreSQL working?

Advanced Achievements with MySQL has been tested and is used flawlessly by hundreds of servers on a daily basis. Please ensure that your database is correctly configured, that you have specified the correct username, password and address (which must include the database name). Also do one full restart of your server (`/aach reload` is not sufficient). If you still can't get it working, please send me your login information privately and I will send you back the correct configurations to insert in *config.yml*.

For information about how to set up PostgreSQL, please visit the [Installation](https://github.com/PyvesB/AdvancedAchievements/wiki/Installation) section of this Wiki.

#### 6. Why is the plugin not working or why am I getting errors in the console?

Please view the error logs of your server for more information. You may have violated the YAML syntax. Rules are very strict for *.yml* files, please check your syntax using [this checker](http://yaml-online-parser.appspot.com).

Also, you should not delete any top level parameters from the configuration file, or you may get spammed by errors in the console (example: `NullPointerException`). If you want to disable a category, add it to the `DisabledCategories` list and set the category to `{}`. If you haven't altered the config, please open an issue.

#### 7. Why is everything messed up in the /aach list GUI?

If you don't want the obfuscation effect, set `ObfuscateNotReceived` to false in the configuration. Also, use `F3 + H` when playing to hide the objects extra information.

#### 8. Why can players get items out of the /aach list GUI?

You most likely have a string encoding problem; UTF-8 is used by default in Advanced Achievements. Check the `list-gui-title` parameter in your *lang.yml* file.

#### 9. Why are achievement descriptions greyed out in the /aach list GUI?

When an achievement has not yet been received, the plugin replaces any colours you have specified in your configuration (for instance the `Goal` parameter of an achievement) and displays texts in grey and italic.

***

### Other

#### 10. Can the dev add support for MCMMO, MythicMobs or any other exotic plugin?

This has been requested quite a few times and I will personally not be adding such features, but feel free to open a pull request with your own implementation. These are not plugins I use, therefore I don't know anything about them and I am not interested in working with them. This is applicable to any other non standard plugin.

#### 11. Why isn't the dev responding to my messages?

I am active on various websites, but tend to only reply to messages posted on GitHub, especially if you are lacking basic good manners (for instance saying "hello" or "thank you"). If you need help or want to make a request, please use the [issue tracker](https://github.com/PyvesB/AdvancedAchievements/issues), which serves as a centralised and organised place to provide efficient support.