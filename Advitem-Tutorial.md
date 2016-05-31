This is a tutorial about the advanced item API. You can learn more about it in the [[official documentation|advitem (API)]].

Be sure to know the basics about the DungeonMap APIs, before you start with this tutorial.
First off, you should start your program by loading dcore (if needed) & advitem.

```lua
if not dcore then
    os.loadAPI(":dungeon/dcore/apis/dcore")
end
dcore.requireAPI("advitem")
```

Advitem, at it's core, is very simple and easy to use. Advitem & it's sisters APIs are all based off of objects.
To start with Advitem, you must create a table with the arguments you want to use. These include itemType, rarity, etc. See [[advitem|advitem (API)]] for more information. For this example, we'll just use a basic table only giving the level and not anything else. Nest these arguments in the function [[advitem.newItem()|advitem (API)#advitemnewitem]].

```lua
local item = advitem.newItem({itemLevel = 100})
```

This won't remain for long, since we must call functions on this using the symbol ":". See [[advitem|advitem (API)]] for a full list of them, but in this case we will just skip directly to creating the item.

```lua
local item_data = advitem.newItem({itemLevel = 100}):autoNBT()
```

This will automatically set everything, and then return the NBT in "item_data". item_data is split into two parts, item_data["id"], the item ID, and item_data["tag"], the actual data. 
Now, you can pump the data into dcore.getNBTStringFromTable to get the NBT string you should put at the end of a give command. Now, let's mix everything together to make one program.

```lua
if not dcore then
    os.loadAPI(":dungeon/dcore/apis/dcore")
end
dcore.requireAPI("advitem")
local item_data = advitem.newItem({itemLevel = 100}):autoNBT()
commands.exec("/give @a " .. item_data["id"] .. " 1 0 " .. dcore.getNBTStringFromTable(item_data["tag"]))
```

Run this program, and you'll get your item in your inventory.
It should be noted as well that if the level is low enough, then there is a chance that no item will spawn.