This API stores various item data. This is the go-to API, if you want to get information about items, like durability, ID or name.

***

### Functions
* [[getItem|items (API)#itemsgetitem]]
* [[setItem|items (API)#itemssetitem]]
* [[getName|items (API)#itemsgetname]]
* [[getIDWithName|items (API)#itemsgetidwithname]]
* [[getIDWithID|items (API)#itemsgetidwithid]]
* [[getItemWithStringID|items (API)#itemsgetitemwithstringid]]
* [[getDurability|items (API)#itemsgetdurability]]
* [[useRightItemID|items (API)#itemsuserightitemid]]
* [[useRightItemIDForVillager|items (API)#itemsuserightitemidforvillager]]
* [[getAllItemsOfType|items (API)#itemsgetallitemsoftype]]
* [[getOneItemWithTag|items (API)#itemsgetoneitemwithtag]]
* [[registerItemType|items (API)#itemsregisteritemtype]]
* [[getItemTypesOfParent|items (API)#itemsgetitemtypesofparent]]

There's more functions, this is WIP

***  
### ``items.getItem()``
**Arguments**: \[number\] (pre-1.7 item ID)  
**Returns**: \[nil\]  
Returns the table for a pre-1.7 item ID. See the top of the [[items API file|https://github.com/wergat/DungeonMap/blob/master/dcore/apis/items]].

***  
### ``items.setItem()``
**Arguments**: \[number|table\] (pre-1.7 item ID, table for that item)  
**Returns**: \[nil\]  
Adds an item to the list with the ID given and the table given.

***
### ``items.getName()``
**Arguments**: \[number\] (pre-1.7 item ID)  
**Returns**: \[string\] (display name of item)  
Returns the display name of an item.

***
### ``items.getIDWithName()``
**Arguments**: \[string\] (display name of item)  
**Returns**: \[number\] (pre-1.7 item ID)  
Converts the display name of an item to a pre-1.7 item ID.
For example, "Iron Chestplate" will convert to 307.

***
### ``items.getIDWithID()``
**Arguments**: \[string\] (item ID)  
**Returns**: \[number\] (pre-1.7 item ID)  
Converts any item ID to a pre-1.7 item ID.
For example, "minecraft:iron_chestplate" will convert to 307, or "307" will convert to 307.

***
### ``items.getItemWithStringID()``
**Arguments**: \[string\] (post-1.7 item ID)  
**Returns**: \[number\] (pre-1.7 item ID)  
Returns an item table for a post-1.7 item ID.

***
### ``items.getDurability()``
**Arguments**: \[number or string\] (item ID)  
**Returns**: \[number\] (maximum durability of item)  
Returns the maximum durability of an item, or errors if it could not be found.

***
### ``items.useRightItemID()``
**Arguments**: \[number or string\] (item ID)  
**Returns**: \[number or string\] (proper ID)  
Converts a pre-1.7 ID or post-1.7 ID to its proper form depending on the config.

***
### ``items.useRightItemIDForVillager()``
**Arguments**: \[number or string\] (item ID)  
**Returns**: \[number or string\] (proper ID)  
See [[getIDWithID|items (API)#itemsgetidwithid]].

***
### ``items.getAllItemsOfType()``
**Arguments**: \[string or table\] (type to search for, or table of types to search for)  
**Returns**: \[table\] (items of type specified)  
Returns all items of the type(s) specified as numbers like {1,2,3}.

***
### ``items.getOneItemWithTag()``
**Arguments**: \[string or table\] (type to search for, or table of types to search for)  
**Returns**: \[number\] (randomized item of type specified)  
Returns a randomized item of the type selected based off of [[getAllItemsOfType|items (API)#itemsgetallitemsoftype]].

***
### ``items.registerItemType()``
**Arguments**: \[string|string or table\] (table in itemtypes, data)  
**Returns**: \[nil\] (randomized item of type specified)  
Adds a new item type in the table itemTypes.

***
### ``items.getItemTypesOfParent()``
**Arguments**: \[string\] (name of table in itemtypes [parent])  
**Returns**: \[table\] (the item type table in itemTypes; itemTypes[parent])  
Returns the item types of the parent string given.

***