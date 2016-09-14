_Please read carefully before requesting help or complaining about any issues. Also ensure that you are using the latest version of the plugin (3.0.5), that you have read the other parts of the documentation, that you have correctly set the permissions and that you have restarted your server if you are having issues._

# General questions about the configuration

### Name, DisplayName, Goal and Message, what's all this about?

* Name: used by the database, and when you use the /aach delete and /aach check commands. Compulsory.
* DisplayName: used in books, in the list GUI and when receiving an achievement. If not found, Name will be used.
* Message: used in books, in the list GUI and when receiving an achievement. Compulsory.
* Goal: used in the list GUI and when achievement not yet received. If not found, Message will be used.

### How can I hide a category in /aach list GUI?

Simply set its name to "" in lang.yml. This will not disable the achievement at a global level.

# Issues

### Why don't the items I specify for the achievements or rewards work?

Item IDs are not supported, as they are deprecated and will likely be deleted from a future Minecraft version. Make sure you are using the Material names from [this page](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/Material.html); specify the names fully in lower-case. Metadata information is still currently supported for the *Places*, *Crafts* and *Breaks* achievements; for instance *log:1* is spruce wood.

### I have been using the plugin for a while and have set new achievements, why do some players not receive them?

You must make sure that the achievement you are setting has a threshold higher than the maximum statistic of all players. The plugin acts in a lazy way to boost performance, and gives an achievement when the exact threshold is met in most cases. If you set an achievement for 150 fish caught, but if one of your players has already caught 156 fish, he will NOT receive the new achievement. Nevertheless, feel free to manually edit the statistics in the database.

There are some exceptions to this behaviour. The new achievements for _Distance_, _PlayedTime_, _Crafts_ and _MaxLevel_ achievements will be received no matter what. You can also freely add new sub-categories in the _Crafts_, _Breaks_, _Kills_ or _Places_ categories, as the statistics were previsouly not tracked. The same goes if you decide to enable a category that was previously listed in _DisabledCategories_.

### I have changed the Name parameter of an achievement, why do players who had previously received it no longer have it?

Yes, it's logical as the names in the database aren't changed, only the one in the config. You must also update the values in the database. More generally, you should only change DisplayNames, Messages and Goals, not Names.

### Why is the plugin not working, even /aach?

Please view the error logs of your server for more information. You most likely violated the YAML syntax. Rules are very strict for *.yml* files, please check your syntax using [this checker](http://yaml-online-parser.appspot.com).

### Why isn't MySQL/PostgreSQL working?

Advanced Achievements with MySQL has been tested and is used flawlessly by many servers on a daily basis. Please ensure you have specified a correct username and password, as well as the correct address of you database, including its name; also do one full restart of your server (*/aach reload* is not sufficient). If you still can't get it working, please send me your login information privately and I will send you back the correct configurations to insert in *config.yml*.

For information about how to set up PostgreSQL, please visit the Installation section of the wiki.

### Why am I getting errors in the console?

You must not delete any main category from the configuration file, or you may get multiple errors in the console (example: NullPointerException); if you haven't altered the config, please open an issue.

### Why is everything messed up in /aach list GUI?

If you don't want the obfuscation effect, set ObfuscateNotReceived to false in the configuration. Also, use F3 + H when playing to hide the objects extra information.

### Why can players get items out of the /aach list GUI?

You most likely have a string encoding problem; UTF-8 is used by default in Advanced Achievements. Check the "list-gui-title" in your *lang.yml* file.

# Other

### Can the dev add support for MCMMO (or any other exotic plugin)?

This has been requested quite a few times, and it will not be added (unless another dev takes care of it). I do not use this plugin, and it would take me days to read the documentation to know what it's about, set it up, test it extensively to figure out what achievement categories to add, read the API documentation and get a hang of it, and finally do the coding. All this for something that most of the active supporters/donators of the plugin and myself wouldn't use. This is applicable to any other non standard plugin.

### Why isn't the dev responding to my PMs?

I tend to only respond to PMs for matters strictly relating to the code or donations, especially if there is a lack of basic good manners in your PM (for instance saying "hello" or "thank you"). If you need help or want to make a request, please use the [issue tracker](https://github.com/PyvesB/AdvancedAchievements/issues).