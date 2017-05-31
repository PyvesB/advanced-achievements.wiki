### Commands

| Command | Default Permission | Description  |
|:-------------:| :-----: | :-----|
|**/aach** or **/aach help** | none | Displays Advanced Achievements's help. You can hover or click on the commands. |
|**/aach info** | none | Displays various information about the plugin. |
|**/aach book** | true | Creates a book listing the achievements of the player. Chronological or reverse ordering of achievements can be toggled with the `BookChronologicalOrder` parameter in _config.yml_. |
|**/aach stats** | true | Displays the number of achievements the player has received and the total amount available. Special effect and sound if player has all the achievements. |
|**/aach list** | true | Displays a GUI containing all the achievements and the current progress for each one. Many customisation options in _config.yml_ and _gui.yml_.|
|**/aach top** | true | Displays global rankings. Set the list length with the `TopList` parameter in _config.yml_. Special effect and sound if player is in the top list. |
|**/aach week** | true | Displays weekly rankings. Set the list length with the `TopList` parameter in _config.yml_. Special effect and sound if player has all the achievements.|
|**/aach month** | true | Displays monthly rankings. Set the list length with the `TopList` parameter in _config.yml_. Special effect and sound if player has all the achievements.|
|**/aach toggle** | true | Overrides the `ChatNotify` _config.yml_ parameter on a per player basis. |
|**???** | true | A small easter egg command. |
|**/aach generate** | op | Generates advancements, one for each achievement specified in _config.yml_. When an achievement is awarded by Advanced Achievements, the corresponding advancement is also given to the player. Command may be slow, due to the way the advancement system is implemented in Minecraft/CraftBukkit, and is still in beta stage. No effect on Minecraft versions prior to 1.12. |
|**/aach give _ach name_** | op | Gives the achievement _ach_ to the player _name_. Only achievements in the `Commands` category may be used with their section name (for instance `/aach give yourAch1 DarkPyves`). Player must be online. Supports TAB auto-completion for _ach_ and _name_. |
|**/aach check _ach name_** | op | Checks if player _name_ has received achievement _ach_ (use full `Name` parameter specified in _config.yml_, including colours if any). Player must be online. Supports TAB auto-completion for _ach_ and _name_. |
|**/aach delete _ach name_** | op | Deletes the achievement _ach_ from the player _name_ (use full `Name` parameter specified in _config.yml_, including colours if any). Does not reset the corresponding database statistic. Player must be online. Supports TAB auto-completion for _ach_ and _name_. |
|**/aach reset _cat name_** | op | Deletes the statistics for achievement category _cat_ and player _name_ (use full category name as specified in configuration). Does not reset the corresponding achievements from the same category. For achievement with sub-categories (`Places`, `Crafts`, `Kills` and `Breaks`), all statistics for all sub-categories are reset. Player must be online. Player must be online. Supports TAB auto-completion for _cat_ and _name_. |
|**/aach reload** | op | Reloads most of the plugin's configuration options. Verify the information in _config.yml_ to get the parameters that are not covered by this command. |

***

### Permissions

A complete list of permissions with their description can be found [here](https://github.com/PyvesB/AdvancedAchievements/blob/master/src/main/resources/plugin.yml).