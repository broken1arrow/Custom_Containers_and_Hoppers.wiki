All permissions inside the plugin. Give cheststorage.open.* permission will give also the children perm too. 

## Default set player permissions 
You has to set it to false in your permission plugin to deny one or several perms in the list. 

### Open recipe menu and filter menu.
  `cch.open.* `
* children
```  
         cch.open.linkcontainer
         cch.open.craftingcontainer 
```
### Open main menu.
  `cch.mainmenu.* `
* children
```
      cch.command.menu
      cch.command.ch.menu
      cch.mainmenu.openpartylist
      cch.mainmenu.opensettings
      cch.mainmenu.opencontainerdata 
```
  
### Settings player can change.
  `cheststorage.settingsmenu.*`
*  children
```
      cch.settings.suction_border
      cch.settings.hologram
      cch.settings.effects_container
      cch.settings.timer_setting
      cch.settings.effects_container_place
      cch.settings.show_effects_crafitems
      cch.settings.show_effects_selltems
      cch.settings.sound_effects_craftems
      cch.settings.sound_effects_selltems
      cch.settings.sound_effects_container_pickupitems
      cch.settings.sound_effects_openclose
      cch.settings.display_player_nameonholo
      cch.settings.sound.effects_container_place
  
```
### When right click on link and suction container, open link/suction menu.
  `cheststorage.link.suction.menu.*`
* children
```
      cch.link.suction.menu.linkcontainer
      cch.link.suction.menu.upgrade
      cch.link.suction.menu.whiteblacklist
```

## Admin permissions, is not set default.
  `cch.admin.*`
* children
```
      cch.forceopen.gui
      cch.open.*
      cch.mainmenu.*
      cch.settingsmenu.*
      cch.link.suction.menu*
      cch.admin.command.reload
      cch.admin.command.give
```