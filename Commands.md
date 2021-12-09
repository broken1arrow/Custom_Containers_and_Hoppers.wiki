
Command Name | Permission | Explanation
------------ | ------------- | -------------
/cch import `<pluginName> <container type you want to import> <filename> <upgradename>` | cheststorage.admin.command.import | Import data from other plugin.
/cch import save <yes,no> | cheststorage.admin.command.import | after import save it to database and/or to cache too.
/cch reload | cheststorage.admin.command.reload | reload the yaml settings.
/cch give `<playername> <type of container> <filename> <upgradename> <amount> ` | cheststorage.admin.command.give | give a container to a player or use it in console. 
/cch transfer `<SQlittle,MySql>`| cheststorage.admin.command.transfer | transfer data to or from SQLite to MySql or opposite.
/cch menu | cheststorage.command.menu | open the main menu used for players.


## Import command
Depending on with plugin you import from (support wildchest and jetshopper). 

The <container type you want to import> Is for wildchest if is auto_crafter,sell_chest,storage_unit,large_chest or chunk_collector. In jetsHoppers is if you has split it up in different types of hoppers like one only for suction and one type only for linking for example.

The <filename> is the filename in chestStorage you want to link settings from.

The <upgradename> is the upgrade name you has inside the container settings. All containers has one level, but hopper type can have several. Check image below, this is for default generated file and the level is I.

![](https://i.imgur.com/CNjy0bh.png)

### Chest import save 
is when you has import all data you want and now you want to save it (it is loaded to a temporary cache and will be cleaned after import). Yes or no is if you want to load it to cache or it will load next server restart or when player open the imported container (depending on your settings).

## Reload command
Reload all yaml files, including chest and hopper settings folder.

## Give command
Will give you a container after how you has set it up inside the yaml file. 

The <filename> in Chest and hopper settings in chestStorage you want to take settings from.

The <upgradename> is only some types some has this option (other container´s has only one upgrade). Can look like this on the image, recommend you only change this before you start to use that yaml file (The containers use that file will stop work if you change it after you already placed containers with the old update name). 

![](https://i.imgur.com/6rxxrhJ.png)

## Transfer command 
will move the data to or from MySQL (depending what you chose). Depending on your settings, it will ether only save to database or/and to cache (depending on settings in databaseSettings.yml).

## Menu command 
Is the main menu for players, here can players change settings (if chest shall have effects,sound and soo on), has a party where players can invite other players, to open filter menu for link and suction containers, change which blocks container are linked too and upgrade the hopper. For the crafting chest he can change recipe for crafting-chest (will not change ho some can open the "normal chest inventory"). 
