# Custom events you can use.

This plugin has several custom events, for your convenience. If you want to stop or change items (even move them to a different inventory).
See https://github.com/broken1arrow/CustomContainersAndHoppersAPI for more info.

## This event gets triggered before the item gets teleported to inventory. 


```

	@EventHandler
	public void onTeleportItems(final PreHopperTeleportEvent event) {
		//You have asses to isCancelled() and setCancelled() and where 
		//it send items from and too and the array of items it try to teleport.  
	}

```


## This event gets triggered after items get teleported to inventory.


```
	@EventHandler
	public void onTeleportItemsAfter(final PostHopperTeleportEvent  event) {
		//Is more like monitor if the item get send, you have this method to check it 
		//isItemTeleported() and rest are same as PreHopperTeleportEvent (but you can´t cancelled the event).  
	}
```

## This event gets triggered before the item gets moved to inventory (is similar to bukkit InventoryMoveItemEvent).


```
	@EventHandler
	public void hoperMoveItem(final PreHopperMoveItemEvent event) {
		//add your code here, you have acres to isCancelled() and setCancelled() and
		//locations from and to container (get only triggered if item try to move to conatiner or 
		//from container if hopper are connected).
	}

```


## This event gets triggered before the item gets picked up.


```
	@EventHandler
	public void hoperMoveItem(final PreSuctionEvent event) {
		//add your code here, you have acres to isCancelled() and setCancelled() and
		//locations from the item location and to container (this event get trigged when hopper try pick up 
		//items).
	}

```
