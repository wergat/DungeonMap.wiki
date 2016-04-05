This tutorial is about the setup, basics abou the DungeonMap APIS and modding.  
Be sure you have downloaded the API's and the development enviorment. If you have not done that, here is a tutorial for you. Be sure to use a Command-Computer.

***

To start, just make a new File in the root folder.  
Since you have installed the DevEnv., we can load up the core API with the native API laoder.  
```lua
 os.loadAPI(":dungeon/dcore/apis/dcore")
```
This loads up the core API, wich handles the other API's and contains some important functions.  
It also can load up the other API's you have installed.
```lua
 os.loadAPI("advitem")
```  
This piece of code loads up the [[advitem|advitem]] API, wich can be use to generate items. Now you use any function provieded by the advitem-API, and all the API's it loads up, too. You can, and should, load up any API we provided that way. This way Mod support is provided and the API is laoded as it should. 
***
### Giving you an item via code. 
How about we try to summon an item? For that we need to generate an item, parse that to the NBT and then run a command to summon the item. For this simple example, we do not need anything but the core API.
```lua
 os.loadAPI(":dungeon/dcore/apis/dcore")
```
Loading up the core API, we know that already.  

```lua
 local itemTable = {Count = 1,id = "minecraft:iron_sword"}
```
Lets make a table with some data for the item we want to summon.

```lua
 local itemNBT = dcore.convertTableToNBT({Item = itemTable})
```
The function [[dcore.convertTableToNBT|dcoreconverttabletonbt]] converts any table into NBT that can be used in commands, like /summon, /entitydata or /blockdata. **NBT is not the same as JSON, you cannot use JSON in those commands.** ``itemNBT`` is a string, and can be used easily within any command now.

```lua
 commands.exec("/summon Item ~ ~1 ~ "..itemNBT)
```
Now we can summon that item right above the Command-Computer. This is a really simple command, you can spawn a item even without dcore.convertTableToNBT, but things get complicated quickly. There are more advanced tutorials here for you. 
Here is the whole code again, in a much simpler fashion:
```lua
 commands.summon("Item ~ ~1 ~ "..dcore.convertTableToNBT{Item = {Count = 1,id = "minecraft:iron_sword"}})
```




