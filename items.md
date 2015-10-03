This API stores varios item data. This is the go-to API, if you want to get informations about items, like durability, ID or name.

***

### Functions
[getItem(itemID)](#get-item) <br>
[setItem(itemID,data)](#set-item) <br>
[getName(itemID)](#get-name) <br>
[getIDWithName(itemName)](#get-it-with-name) <br>
[getDurability(itemID)](#get-durability) <br>

***

### <u>getItem</u> <a name="get-item"></a>
Use this function to get table full of informations for a specific item, using it's ID.
```lua
-- Requires itemID as input (number)
local itemID = 299

-- Returns item data (table)
local itemData = items.getItem(itemID)

-- Prints the name of the item with id 299, a leather tunic.
print(itemData["Name])``` 
