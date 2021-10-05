# Commands


CommandName | Permission | Explanation
------------ | ------------- | -------------
/chest import `<pluginName> <container type you want to import> <filename> <upgradename>` | cheststorage.admin.command.import | Import data from other plugin.
/chest import save <yes,no> | cheststorage.admin.command.import | after import save it to database and/or to cache too.
/chest reload | cheststorage.admin.command.reload | reload the yaml settings.
/chest give `<pluginName> <filename> <upgradename>` | cheststorage.admin.command.transfer | transfer data to or from SQLite to MySql or opposite.
/chest transfer `<SQlittle,MySql>`| cheststorage.admin.command.import | Import data from other plugin.
/chest menu | cheststorage.command.menu | open the main menu used for players.


## Import command
Depending on with plugin you import from (support wildchest and jetshopper). 

The <container type you want to import> Is for wildchest if is auto_crafter,sell_chest,storage_unit,large_chest or chunk_collector. In jetsHoppers is if you has split it up in different types of hoppers like one only for suction and one type only for linking for example.

The <filename> is the filename in chestStorage you want to link settings from.

The <upgradename> is the upgrade name you has inside the container settings. All containers has one level, but hopper type can have several. Check image below, this is for default generated file and the level is I.

![](https://i.imgur.com/CNjy0bh.png)

/chest import save command is when you has import all data you want and now you want to save it (it is loaded to a temporary cache and will be cleaned after import). Yes or no is if you want to load it to cache or it will load next server restart or when player open the imported container (depending on your settings).