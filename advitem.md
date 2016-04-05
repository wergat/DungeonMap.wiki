Advitem is an API designed to randomize the creation of armor and weapons with properties like enchantments and attribute modifiers. This API can be used to generate random items for mobs to wear, villagers to trade with or to equip the player with.

### Function List
* [[advitem|advitem#advitemnewitem]]
* [[getRarityColor|advitem#advitemgetraritycolor]]
* [[getRarityLevelOfItem|advitem#advitemgetraritylevelofitem]]
* [[getEnchantmentForItem|advitem#advitemgetenchantmentforitem]]
* [[registerWeapon|advitem#advitemregisterweapon]]
* [[registerArmor|advitem#advitemregisterarmor]]
* [[registerAttribute|advitem#advitemregisterattribute]]
* [[getAttribute|advitem#advitemgetattribute]]
* [[getAttributeForItem|advitem#advitemgetattributeforitem]]
* [[registerAttributeType|advitem#advitemregisterattributetype]]
* [[getEquipmentForChest|advitem#advitemgetequipmentforchest]]

### Tutorials about this topic
* Part 1
* Part 2
* Part 3

***

### ``advitem.newItem()``
Creates a new Item using some Inputs. This is the main function of this api you will be using.  

**Arguments**: [String|Table]  
* String: Type of item, see itemtypes for more informations.  
* Table: Varios table indexies can be used as input.  
  `` itemType ``: Type of the item, just like the string input.  
  `` rarity ``: Rarity of the item, see further below.  
  `` rarityMinLevel ``: Minimum Rarity of the item, higher values will be randomized.  
  `` attributes ``: Set some attributes like enchantments and attribute modifiers yourself.  
  `` itemLevel ``: Higher value -> Higher item value.  
  `` itemTier ``: Tier of the item, look this up in items.  

**Returns**: [Item Object]

***
### ``advitem.getRarityColor()``  
** Arguments **: []  
** Returns **: []  
***  
### ``advitem.getRarityLevelOfItem()``
** Arguments **: []  
** Returns **: [] 
### ``advitem.getEnchantmentForItem()``
** Arguments **: []  
** Returns **: [] 
### ``advitem.registerWeapon()``
** Arguments **: []  
** Returns **: []  
***  
### ``advitem.registerArmor()``
** Arguments **: []  
** Returns **: []  
***  
### ``advitem.registerAttribute()``
** Arguments **: []  
** Returns **: []  
***  
### ``advitem.getAttribute()``
** Arguments **: []  
** Returns **: []  
***  
### ``advitem.getAttributeForItem()``
** Arguments **: []  
** Returns **: []  
***  
### ``advitem.registerAttributeType()``
** Arguments **: []  
** Returns **: []  
***  
### ``advitem.getEquipmentForChest()``
** Arguments **: []  
** Returns **: []  
***  



In this tutorial, we'll create a sample program in the root directory ("/") that requires and uses Advitem.
First of all, we need to load dcore (nothing works without it) and request Advitem. Put these lines at the start of your program:

```lua
os.loadAPI(":dungeon/apis/dcore")
dcore.requireAPI("advitem")
```

Good, now we can call functions from Advitem.
To use Advitem, you must first create the actual item. You can do this like:

```lua
local tagtable, more = advitem.getEquipment(200,nil,"player")
```

The function parameters are: advitem.getEquipment(difficulty,type,mob_type,forceQ,enable_easter_egg).

Type can be 1-5, 1 being weapon, 2 being boots, etc. mob_type can be "zombie", but usually it's "player", saying it's meant for people that actually have brains and kidneys and stuff.

It should be noted that if the level is low enough then Advitem doesn't have to return something: to counter this, we should wrap our give command in an if statement.

```lua
if tagtable.tag then
    --There's an item, let's make the item!
else
    --Woops, no item, let's not make the item.
    print("Did not get item.")
end
```

More contains some extra tidbits that aren't helpful at all. Tagtable is where we get everything.
We need to create a /give with this info. First of all, we need the ID. Thankfully, advitem supplies this for us: tagtable.id. Start your command like so:

```lua
local command = "/give @p " ..  tagtable.id .. " 1 0 "
```

After we set the ID, the count, and the data value (which is not provided, since it is useless), we need the datatag.

As always, Advitem defines the datatag for us as tagtable.tag. Unfortunately, it's not a string, it's a table.
Thankfully, dcore (we included this in the first line of our program) supplies a function to convert tables given by APIs into a string: dcore.getNBTStringFromTable.
So, using this function, we can add the last tidbit to our command:

```lua
command = command .. dcore.getNBTStringFromTable(tagtable.tag)
```

After this, you can run your command using commands.exec.

```lua
commands.exec(command)
```

Your program should look like this:
```lua
os.loadAPI(":dungeon/apis/dcore")
dcore.requireAPI("advitem")
local tagtable, more = advitem.getEquipment(200,nil,"player")
if tagtable.tag then
    local command = "/give @p " .. tagtable.id .. " 1 0 "
    command = command .. dcore.getNBTStringFromTable(tagtable.tag)
    commands.exec(command)
else
    print("No item given.")
end
```

A randomized piece of equipment should appear in your inventory after running it. If it does, congratulations, your program works! If not, then your installation is probably messed up or you forgot a space in the command variable.
***
