### Summary

The Terminal is a block that can request items from your network. When attached to an itemduct, it can see all items available from that duct. To be able to request items, you need to insert a [[Requester]] into the requester slot. If an item is requested, it will travel to the internal inventory of the Terminal. If an item is not available, the Terminal will attempt to craft it using a [[Crafter]].

![Terminal GUI](https://user-images.githubusercontent.com/7745457/124736802-a7f49d00-df17-11eb-9964-cb6d556c6258.png)

### Crafting Tab

The Terminal has a tab called "Crafting". Inside you can specify a recipe in the crafting grid using items. The items will not be consumed. If you request the recipe it will request all items you're still missing. If you want to craft a chest and you already have 2 planks, it will only request 6 more.

### Request List

To the right of the Requester slot are the list of items currently being requested. You can cancel these requests if you wish. All ongoing crafting operations will be cancelled.

### Recipe

![Terminal Recipe](https://user-images.githubusercontent.com/7745457/124737090-edb16580-df17-11eb-9f35-1fb3d9849d18.png)

_Recipe of the Terminal_

* 1 [[Network Manager]]
* 2 Itemducts
* 1 Machine Frame (or Iron Block if Thermal Expansion is missing)
* 2 Copper Gears
* 1 Redstone Reception Coil