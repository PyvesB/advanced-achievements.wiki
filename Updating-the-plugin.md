### General procedure

The plugin usually enforces compatibility with any previous version. Changes are automatically performed to the database and new parameters are added at the end of your _config.yml_ and _lang.yml_ files. Just replace your old version of the plugin by the latest one, and let the server restart (reloads are not recommended for upgrades). There are nevertheless a few point to bear in mind while upgrading:

### Upgrading to a version with new categories

When new achievement categories are added to the plugin (for instance _PlayerCommands_), they are also automatically added to the _DisabledCategories_ list during the upgrade. Don't forget to remove them from the list once you're done creating the corresponding achievements!

### Upgrading from a version between 2.5.2 and 2.5.6

Do a backup of you database before upgrading. From version 3.0 onwards, although there is a new separation between _Name_ and _DisplayName_, you should not change any of your achievement _Name_ parameters, as these are the ones currently used by your database. You can use more database-friendly _Name_ parameters for new achievements you create.

If you want to use PostgreSQL, you will have to add the new configuration parameters in your _config.yml_ manually (simply copy-paste from default configuration).

### Upgrading from a version older than 2.5.2

You should generate a whole new _config.yml_ and _lang.yml_ with the latest plugin version, in order to get all the new fields that were added in the newer versions.