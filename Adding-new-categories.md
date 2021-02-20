Adding simple categories directly in Advanced Achievements is really easy and does not require advanced Java knowledge: it's mostly a matter of following the code that's already written! Let's take the example of the `Eggs` achievement category and see how it's built.


* In [NormalAchievements.java](https://github.com/PyvesB/advanced-achievements/blob/master/advanced-achievements-api/src/main/java/com/hm/achievement/category/NormalAchievements.java#L17), there is an entry declaring the achievement category:
  ````java
  EGGS("Eggs"),
  ````
* There is a file [EggsListener.java](https://github.com/PyvesB/advanced-achievements/blob/master/advanced-achievements-plugin/src/main/java/com/hm/achievement/listener/statistics/EggsListener.java) which keeps track of statistic increases for that category. Some highlights:
  * an import statement is defined for the [PlayerEggThrowEvent](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/event/player/PlayerEggThrowEvent.html) on [line 10](https://github.com/PyvesB/advanced-achievements/blob/master/advanced-achievements-plugin/src/main/java/com/hm/achievement/listener/statistics/EggsListener.java#L10): `import org.bukkit.event.player.PlayerEggThrowEvent;`
  * the achievement declaration from [NormalAchievements.java](https://github.com/PyvesB/advanced-achievements/blob/master/advanced-achievements-api/src/main/java/com/hm/achievement/category/NormalAchievements.java#L17) is specified on [line 28](https://github.com/PyvesB/advanced-achievements/blob/master/advanced-achievements-plugin/src/main/java/com/hm/achievement/listener/statistics/EggsListener.java#L28): `super(NormalAchievements.EGGS, ...`
  * the aforementioned Bukkit event is used on [line 32](https://github.com/PyvesB/advanced-achievements/blob/master/advanced-achievements-plugin/src/main/java/com/hm/achievement/listener/statistics/EggsListener.java#L32): `... onPlayerEggThrow(PlayerEggThrowEvent event) ...`
  * all the rest of the code in the file will be common for most other achievement categories.
* In [ReloadableModule.java](https://github.com/PyvesB/advanced-achievements/blob/master/advanced-achievements-plugin/src/main/java/com/hm/achievement/module/ReloadableModule.java#L152), a few lines of code make sure that the category is properly configured when the plugin starts up:
  ````
  @Binds
  @IntoSet
  abstract Reloadable bindEggsListener(EggsListener eggsListener);
  ````
  Don't forget the `import` statement towards the top of the file, on [line 28](https://github.com/PyvesB/advanced-achievements/blob/master/advanced-achievements-plugin/src/main/java/com/hm/achievement/module/ReloadableModule.java#L28): `import com.hm.achievement.listener.statistics.EggsListener;`
* Default permissions are configured in _plugin.yml_:
  * on [lines 197 to 199](https://github.com/PyvesB/advanced-achievements/blob/b7648c0865d41b04f7bfc8370c3eaae7932c01b3/advanced-achievements-plugin/src/main/resources/plugin.yml#L197), the permission for the `Eggs` category is defined:
    ````
    achievement.count.eggs:
    description: Allows egg statistics in database to increase.
    default: true
    ````
  * on [line 107](https://github.com/PyvesB/advanced-achievements/blob/b7648c0865d41b04f7bfc8370c3eaae7932c01b3/advanced-achievements-plugin/src/main/resources/plugin.yml#L107), `achievement.count.eggs: true` ensures that any player who has the parent permission `achievement.count.*` will also have the eggs one.
* The default category name displayed in the GUI is defined in _lang.yml_ on [line 160](https://github.com/PyvesB/advanced-achievements/blob/b7648c0865d41b04f7bfc8370c3eaae7932c01b3/advanced-achievements-plugin/src/main/resources/lang.yml#L160): `list-eggs: "Eggs Thrown"`
* The default category item displayed in the GUI is defined in _gui.yml_ on [lines 68 and 69](https://github.com/PyvesB/advanced-achievements/blob/b7648c0865d41b04f7bfc8370c3eaae7932c01b3/advanced-achievements-plugin/src/main/resources/gui.yml#L68): 
  ````
  Eggs:
    Item: egg
  ````
  All material names defined [here](https://github.com/PyvesB/advanced-achievements/wiki/Material-names) can be used for the item.

That's all! If you've created a new category and happy with your work, why not contribute and open a pull request?