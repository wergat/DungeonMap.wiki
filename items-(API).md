This API stores varios item data. This is the go-to API, if you want to get informations about items, like durability, ID or name.

***

### Functions
* [[getItem|#itemsgetitem]]
* [[setItem|#itemssetitem]]
* [[getName|#itemsgetname]]
* [[getIDWithName|#itemsgetidwithname]]
* [[getDurability|#itemsgetdurability]]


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