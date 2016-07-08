This API stores various item data. This is the go-to API, if you want to get information about items, like durability, ID or name.

***

### Functions
* [[getItem|items (API)#itemsgetitem]]
* [[setItem|items (API)#itemssetitem]]
* [[getName|items (API)#itemsgetname]]
* [[getIDWithName|items (API)#itemsgetidwithname]]
* [[getDurability|items (API)#itemsgetdurability]]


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
**Arguments**: \[string\] (post-1.7 item ID)  
**Returns**: \[number\] (pre-1.7 item ID)  
Converts a post-1.7 item ID to a pre-1.7 item ID.

***