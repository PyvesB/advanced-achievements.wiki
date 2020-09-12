### Setting your own working copy of the project

Ensure you have a working version of the [JDK](http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html) (Java Development Kit).

Fork the repository by clicking on the *Fork* icon on the top right of the page.  
You can also simply clone or download it by going to the [main page](https://github.com/PyvesB/advanced-achievements).

#### Eclipse

* In Eclipse, go to *File* -> *Import...* -> *Maven* -> *Existing Maven Projects*.
* In the *Root Directory* field, select the location where you downloaded the Advanced Achievements repository.
* Tick the `pom.xml` box that appears in the *Projects* field and click *Finish*.
* To compile the plugin, in the *Package Explorer* window, right click on the imported project, then *Run As* -> *Maven Install*.
* The plugin will be generated in the *target* folder of the project.

#### IntelliJ IDEA

- In IntelliJ IDEA go to *Open..* and open the repository root folder (Your download location)
  - IDEA will run Sync on the maven project - if not click the *Configure maven project* pop-up that appears
- If not yet installed, install *Maven Helper*-plugin to run maven goals inside IDEA (For next steps)
- To compile the plugin, in *Project* right click *AdvancedAchievements* > :gear: *Run Maven* > *install*, this will run `mvn install:install`
- The plugin will be generated in the *target* folder of the project.

For easy PRs:
- Use tabs: *Settings* > *Editor* > *Code Style* > *Java* > *Tabs and indents* > *Use tab character*
- You can run `mvn formatter:format` with :gear: *Run Maven* > *Plugins* > *maven-formatter-plugin* > *formatter:format*

***

### Implementing new categories

Adding simple categories directly in Advanced Achievements is really easy and does not require advanced Java knowledge: it's mostly a matter of following the code that's already written!

* Define a new category by adding a value to the `NormalAchievements.java` enum in the `com.hm.achievement.category` package. For instance:
  ````java
  CATEGORYNAME("CategoryNameInConfigs", "lang-key-for-aach-list", "Default display name", "Comment in config.yml"),
  ````
* Add a new listener class to the `com.hm.achievement.listener.statistics` package. `DropsListener.java` is a very simple example you can use as a reference.
* Add a new binding method in `ReloadableModule.java`, similar to the existing ones.
* Add a new default permission value in _plugin.yml_ (`achievement.count.` followed by the category name in lower case). This file is situated in the _resources_ folder.
* Still in the _resources_ folder, update _config.yml_, _lang.yml_ and _gui.yml to include your new category. You're done!

If you're happy with what you've done, why not contribute and open a pull request?