# API

### Using the API

In your own plugin project, you might want to retrieve data from Advanced Achievements. Here is a table showing which versions of the API are compatible with which versions of the plugin:

| API version | Plugin version |
|:-:| :-: |
| 1.0.0 | >= 5.8.0 |

To integrate with the API, follow these steps:
* Add the following repository and dependency to your _pom.xml_:
````
<repository>
  <id>advanced-achievements-repo</id>
  <url>https://raw.github.com/PyvesB/AdvancedAchievements/mvn-repo/</url>
</repository>
<dependency>
  <groupId>com.hm.achievement</groupId>
  <artifactId>advanced-achievements-api</artifactId>
  <version>1.0.0</version>
  <scope>provided</scope>
</dependency>
````
You can alternatively simply include the full plugin file to the build path of your project, but that approach is not recommended.
* Add a piece of code similar to the following in your project:
````java
import com.hm.achievement.api.AdvancedAchievementsAPI;
import com.hm.achievement.api.AdvancedAchievementsAPIFetcher;
...

Optional<AdvancedAchievementsAPI> advancedAchievementsAPI = APIAdvancedAchievementsAPIFetcher.fetchInstance();
if (advancedAchievementsAPI.isPresent()) {
  advancedAchievementsAPI.get(). ...
}
````
To check beforehand that Advanced Achievements is enabled, use `Bukkit.getPluginManager().isPluginEnabled("AdvancedAchievements")`. If you are unsure whether users will have a recent enough version of Advanced Achievements available, you can retrieve the version with `Bukkit.getPluginManager().getPlugin("AdvancedAchievements").getDescription().getVersion()`.
* Use your `AdvancedAchievementsAPI` object as you wish! The interface with commented method signatures is available [here](https://github.com/PyvesB/AdvancedAchievements/blob/master/advanced-achievements-api/src/main/java/com/hm/achievement/api/AdvancedAchievementsAPI.java). Feel free to open an [issue](https://github.com/PyvesB/AdvancedAchievements/issues) if you need any help!
* Add Advanced Achievements as a dependency or soft-dependency in your _plugin.yml_:
````yaml
# Make Advanced Achievements compulsory:
depend: [AdvancedAchievements]
# Or make Advanced Achievements optional:
softdepend: [AdvancedAchievements]
````

***

### Listening to achievement events

In your own plugin project, you might want to be notified when a player receives an achievement. That's simple and possible since version 5.0 of the plugin!

* Include the API as a Maven dependency as explained in the [previous paragraph](https://github.com/PyvesB/AdvancedAchievements/wiki/Developers#using-the-api).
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
* Make sure you add some code to verify that Advanced Achievements is running with an appropriate version and register the listener to your plugin. For instance in your main plugin class:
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

***

# Modifying the plugin

### Setting your own working copy of the project

Ensure you have a working version of the [JDK](http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html) (Java Development Kit).

#### Eclipse

* Fork the repository by clicking on the *Fork* icon on the top right of the page. You can also simply clone or download it by going to the [main page](https://github.com/PyvesB/AdvancedAchievements).
* In Eclipse, go to *File* -> *Import...* -> *Maven* -> *Existing Maven Projects*.
* In the *Root Directory* field, select the location where you downloaded the Advanced Achievements repository.
* Tick the `pom.xml` box that appears in the *Projects* field and click *Finish*.
* To compile the plugin, in the *Package Explorer* window, right click on the imported project, then *Run As* -> *Maven Install*.
* The plugin will be generated in the *target* folder of the project.

#### IntelliJ

- Fork the repository by clicking on the Fork icon on the top right of the page. You can also simply clone or download it by going to the [main page](https://github.com/PyvesB/AdvancedAchievements).
- In IntelliJ go to *Open..* and open the repository root folder
  - IntelliJ will run Sync on the maven project - if not click the *Configure maven project* pop-up that appears
- If not yet installed, install *Maven Helper*-plugin to run maven goals inside IntelliJ (For next steps)
- To compile the plugin, in *Project* right click *AdvancedAchievements* > :gear: *Run Maven* > *install*, this will run `mvn install:install`
- The plugin will be generated in the *target* folder of the project.

For easy PRs:
- Use tabs: *Settings* > *Editor* > *Code Style* > *Java* > *Tabs and indents* > *Use tab character*
- You can run `mvn formatter:format` with :gear: *Run Maven* > *Plugins* > *maven-formatter-plugin* > *formatter:format*

***

### Implementing new categories

Adding simple categories directly in Advanced Achievements is rather straightforward and does not require advanced Java knowledge: it's mostly a matter of following the code that's already written!

* Define a new category by adding a value to the `NormalAchievements.java` enum in the `com.hm.achievement.category` package. For instance:
````java
// CATEGORYCODENAME("CategoryNameInConfigs", "category-language-parameter-for-gui", "Default Name in GUI", "Comments in config.yml."),
ARROWS("Arrows", "list-arrows", "Arrows Shot", "When an arrow is shot."),
````
* Add a new listener class to the `com.hm.achievement.listener` package. `AchieveDropListener.java` is a very simple example you can use as a reference.
* Add a new field corresponding to your listener class in `PluginLoader.java`. Register your listener in the `registerListeners()` method. Simply follow the existing code.
* Add a new default permission value in _plugin.yml_ (`achievement.count.` followed by the category name in lower case). This file is situated in the _resources_ folder.
* Add a new default GUI item in _gui.yml_. This file is situated in the _resources_ folder.
* Add your achievements for this new category in _config.yml_. You're done!

If you're happy with what you've done, why not contribute and open a pull request?