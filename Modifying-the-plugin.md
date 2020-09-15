### Project setup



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