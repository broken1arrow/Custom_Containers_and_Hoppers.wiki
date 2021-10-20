All permissions inside the plugin. Give cheststorage.open.* permission will give also the children perm too. 

## Default set player permissions 
You has to set it to false in your permission plugin to deny one or several perms in the list. 

### Open recipe menu and filter menu.
  `cheststorage.open.* `
* children
```  
         cheststorage.open.linkcontainer
         cheststorage.open.craftingcontainer 
```
### Open main menu.
  `cheststorage.mainmenu.* `
* children
```
      cheststorage.command.menu
      cheststorage.command.ch.menu
      cheststorage.mainmenu.openpartylist
      cheststorage.mainmenu.opensettings
      cheststorage.mainmenu.opencontainerdata 
```
  
### Settings player can change.
  `cheststorage.settingsmenu.*`
*  children
```
      cheststorage.settings.suction_border
      cheststorage.settings.hologram
      cheststorage.settings.effects_container
      cheststorage.settings.timer_setting
      cheststorage.settings.effects_container_place
      cheststorage.settings.show_effects_crafitems
      cheststorage.settings.show_effects_selltems
      cheststorage.settings.sound_effects_craftems
      cheststorage.settings.sound_effects_selltems
      cheststorage.settings.sound_effects_container_pickupitems
      cheststorage.settings.sound_effects_openclose
      cheststorage.settings.display_player_nameonholo
      cheststorage.settings.sound.effects_container_place
  
```
### When right click on link and suction container, open link/suction menu.
  `cheststorage.link.suction.menu.*`
* children
```
      cheststorage.link.suction.menu.linkcontainer
      cheststorage.link.suction.menu.upgrade
      cheststorage.link.suction.menu.whiteblacklist
```

## Admin permissions, is not set default.
  `cheststorage.admin.*`
* children
```
      cheststorage.forceopen.gui
      cheststorage.open.*
      cheststorage.mainmenu.*
      cheststorage.settingsmenu.*
      cheststorage.link.suction.menu*
      cheststorage.admin.command.reload
      cheststorage.admin.command.give
```