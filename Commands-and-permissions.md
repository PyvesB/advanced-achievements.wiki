### Commands

| Command | Default Permission | Description  |
|:-------------:| :-----: | :-----|
|**/aach** or **/aach help** | none | Displays Advanced Achievements' help. |
|**/aach info** | none | Displays various information about the plugin. |
|**/aach book** | true | Creates a book listing the achievements of the player. Chronological or reverse ordering of achievements (_BookChronologicalOrder_ parameter in configuration). |
|**/aach stats** | true | Displays number of achievements the player has received and total amount available. Special effect and sound if player has all the achievements. |
|**/aach list** | true | Displays a GUI containing all the achievements and the current progress for each one. |
|**/aach top** | true | Displays personal and global ranking. |
|**/aach week** | true | Displays weekly ranking. |
|**/aach month** | true | Displays monthly ranking. |
|**/aach toggle** | true | Overrides the _ChatNotify_ configuration parameter on a per player basis. |
|**???** | true | A small easter egg command. |
|**/aach give _ach name_** | op | Gives the achievement _ach_ to the player _name_. Only achievements in the *Commands* category may be used. Player must be online. |
|**/aach check _ach name_** | op | Checks if player _name_ has received achievement _ach_ (use full *Name* parameter specified in configuration). Player must be online. |
|**/aach delete _ach name_** | op | Deletes the achievement _ach_ from the player _name_ (use full *Name* parameter specified in configuration). Does not reset the corresponding database statistic, so think wisely before using it. Player must be online. |
|**/aach reload** | op | Reloads most of the plugin's configuration options. |

### Permissions

A complete list of permissions with their description can be found [here](https://github.com/PyvesB/AdvancedAchievements/blob/master/src/main/resources/plugin.yml).