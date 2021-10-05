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
      cheststorage.settings.suction_border: true
      cheststorage.settings.hologram: true
      cheststorage.settings.effects_container: true
      cheststorage.settings.timer_setting: true
      cheststorage.settings.effects_container_place: true
      cheststorage.settings.show_effects_crafitems: true
      cheststorage.settings.show_effects_selltems: true
      cheststorage.settings.sound_effects_craftems: true
      cheststorage.settings.sound_effects_selltems: true
      cheststorage.settings.sound_effects_container_pickupitems: true
      cheststorage.settings.sound_effects_openclose: true
      cheststorage.settings.display_player_nameonholo: true
      cheststorage.settings.sound.effects_container_place: true
  
```
### When right click on link and suction container, open link/suction menu.
  `cheststorage.link.suction.menu.*`
* children
```
      cheststorage.link.suction.menu.linkcontainer: true
      cheststorage.link.suction.menu.upgrade: true
      cheststorage.link.suction.menu.whiteblacklist: true
```

## Admin permissions, is not set default.
  `cheststorage.admin.*`
* children
```
      cheststorage.forceopen.gui: true
      cheststorage.open.*: true
      cheststorage.mainmenu.*: true
      cheststorage.settingsmenu.*: true
      cheststorage.link.suction.menu*: true
      cheststorage.admin.command.reload: true
      cheststorage.admin.command.give: true
```