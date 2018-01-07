### Setting your own working copy of the project

Ensure you have a working version of the [JDK](http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html) (Java Development Kit).

The following steps are for the [Eclipse](https://eclipse.org/) development environment, but will be similar on other IDEs.

* Fork the repository by clicking on the *Fork* icon on the top right of the page. You can also simply clone or download it by going to the [main page](https://github.com/PyvesB/AdvancedAchievements).
* In Eclipse, go to *File* -> *Import...* -> *Maven* -> *Existing Maven Projects*.
* In the *Root Directory* field, select the location where you downloaded the Advanced Achievements repository.
* Tick the `pom.xml` box that appears in the *Projects* field and click *Finish*.
* To compile the plugin, in the *Package Explorer* window, right click on the imported project, then *Run As* -> *Maven Install*.
* The plugin will be generated in the *target* folder of the project.

***

### Implementing new categories

Adding simple categories directly in Advanced Achievements is rather straightforward and does not require advanced Java knowledge: it's mostly a matter of following the code that's already written!

* Define a new category by adding a value to the `NormalAchievements.java` enum in the `com.hm.achievement.category` package. For instance:
````java
// CATEGORYCODENAME("CategoryNameInConfigs", "category-language-parameter-for-gui", "Default Name in GUI", "Comments in config.yml."),
ARROWS("Arrows", "list-arrows", "Arrows Shot", "When an arrow is shot."),
````
* Add a new listener class to the `com.hm.achievement.listener` package. `AchieveDropListener.java` is a very simple example you can use as a reference.
* Add a new field corresponding to your listener class in `AdvancedAchievements.java`. Register your listener in the `registerListeners()` method. Simply follow the existing code.
* Add a new default permission value in _plugin.yml_ (`achievement.count.` followed by the category name in lower case). This file is situated in the _resources_ folder.
* Add a new default GUI item in _gui.yml_. This file is situated in the _resources_ folder.
* Add your achievements for this new category in _config.yml_. You're done!

If you're happy with what you've done, why not contribute and open a pull request?

***

### Using the API

In your own plugin project, you might want to retrieve data from Advanced Achievements. Simply integrate with its API!

* Download the latest version of Advanced Achievements from [Bukkit](https://dev.bukkit.org/projects/advanced-achievements) or [Spigot](https://www.spigotmc.org/resources/authors/darkpyves.51327/).
* Add the file to the build path of your project.
* Add a piece of code similar to the following in your project:
````java
import com.hm.achievement.api.AdvancedAchievementsAPI;
import com.hm.achievement.api.AdvancedAchievementsBukkitAPI;
...

if (Bukkit.getPluginManager().isPluginEnabled("AdvancedAchievements")) {
    Plugin pluginInstance = Bukkit.getPluginManager().getPlugin("AdvancedAchievements");
    // Check whether the running version contains the API classes.
    if (Integer.parseInt(Character.toString(pluginInstance.getDescription().getVersion().charAt(0))) >= 5) {
        AdvancedAchievementsAPI advancedAchievementsAPI = AdvancedAchievementsBukkitAPI.linkAdvancedAchievements();
        advancedAchievementsAPI. ...
    }
}
...
````
* Use your `AdvancedAchievementsAPI` object as you wish! The interface with commented method signatures is available [here](https://github.com/PyvesB/AdvancedAchievements/blob/master/src/main/java/com/hm/achievement/api/AdvancedAchievementsAPI.java).
* Add Advanced Achievements as a dependency or soft-dependency in your _plugin.yml_:
````yaml
# Make Advanced Achievements compulsory:
depend: [AdvancedAchievements]
# Or make Advanced Achievements optional:
softdepend: [AdvancedAchievements]
````

***

### Listening to achievement events

In your own plugin project, you might want to be notified when a player receives an achievement. That's simple!

* Download the latest version of Advanced Achievements from [Bukkit](https://dev.bukkit.org/projects/advanced-achievements) or [Spigot](https://www.spigotmc.org/resources/authors/darkpyves.51327/).
* Add the file to the build path of your project.
* Add a new class similar to the following in your project:
````java
import org.bukkit.event.EventHandler;
import org.bukkit.event.EventPriority;
import org.bukkit.event.Listener;
import com.hm.achievement.utils.PlayerAdvancedAchievementEvent;
...

public class PlayerAdvancedAchievementListener implements Listener {

	...

	@EventHandler(priority = EventPriority.NORMAL, ignoreCancelled = true)
	public void onPlayerAdvancedAchievementReception(PlayerAdvancedAchievementEvent event) {
		...
	}
}
````
* Make sure you add some code to verify that Advanced Achievements is running with a minimum version of 5.0, and register the listener to your plugin. For instance in your main plugin class:
````java
...
if (Bukkit.getPluginManager().isPluginEnabled("AdvancedAchievements")) {
    Plugin pluginInstance = Bukkit.getPluginManager().getPlugin("AdvancedAchievements");
    // Check whether the running version contains the PlayerAdvancedAchievementEvent class.
    if (Integer.parseInt(Character.toString(pluginInstance.getDescription().getVersion().charAt(0))) >= 5) {
        getServer().getPluginManager().registerEvents(new PlayerAdvancedAchievementListener(), this);
    }
}
...
````
* Add Advanced Achievements as a dependency or soft-dependency in your _plugin.yml_:
````yaml
# Make Advanced Achievements compulsory:
depend: [AdvancedAchievements]
# Or make Advanced Achievements optional:
softdepend: [AdvancedAchievements]
````
* Congratulations, your listener code will be run each time a player receives an achievement! 