The potion API is the sister of [[advitem|advitem (API)]], except instead of creating randomized items, it creates randomized potions.

### Function List
* [[generatePotionItem|potion (API)#potiongeneratepotionitem]]
* [[generateDropPotion|potion (API)#potiongeneratedroppotion]]
* [[getPotionTableByID|potion (API)#potiongetpotiontablebyid]]
* [[getRandomPotionColor|potion (API)#potiongetrandompotioncolor]]
* [[getPotionDVByPid|potion (API)#potiongetpotiondvbypid]]
* [[getPotionDVByEffectID|potion (API)#potiongetpotiondvbyeffectid]]
* [[prefixOrSuffixName|potion (API)#potionprefixorsuffixname]]
* [[getPotionForChest|potion (API)#potiongetpotionforchest]]



***
### ``potion.generatePotionItem()``  
**Arguments**: \[integer|integer\] (power, optional seed)  
**Returns**: \[table|integer\ (NBT of potion, cost of potion)  
Generates a randomized potion with the level of the potion (power) and an optional random seed.

***
### ``potion.generateDropPotion()``  
**Arguments**: \[integer|integer\] (power, optional seed)  
**Returns**: \[table|string|integer\] (NBT of potion, name of potion, damage of potion)
Generates a randomized potion like [[potion.generatePotionItem|potion (API)#potiongeneratepotionitem]] but parses it to add the cost into the lore, save Price and Seed into the NBT, and returns the name & data value (for /give) as well.

***  
### ``potion.getPotionTableByID()``
**Arguments**: \[number\] (id)  
**Returns**: \[table\]  
Returns an effect table, such as 
```lua
{["name"] = "Speed",["potion"] = "Swiftness",["corrupt"] = true,["good"] = true,["max"] = -1,["allowDuration"] = true,["colorID"] = 2}
```

### ``potion.getRandomPotionColor()``
**Arguments**: \[nil\]  
**Returns**: \[number\]  
Returns a random number from 1 to 14, designed for potion colors. May vary depending on version.

### ``potion.getPotionDVByPid()``
**Arguments**: \[number|boolean\] (color ID, is throwable)  
**Returns**: \[number\]  
Adds 8192 or 16384 to the first input, depending on if the potion is throwable or not.

***  
### ``potion.getPotionDVByEffectID()``
**Arguments**: \[number|boolean\] (effect ID, is throwable)  
**Returns**: \[number\]  
Adds 8192 or 16384 to the color ID specified with the effect ID, depending on if the potion is throwable or not. 

***  
### ``potion.prefixOrSuffixName()``
**Arguments**: \[string|number\] (potion name, optional seed)  
**Returns**: \[string\]  
Adds a random prefix or suffix to the given string and returns it.

***  
### ``potion.getPotionForChest()``
**Arguments**: \[number\] (power)  
**Returns**: \[table\]  
Returns a table suitable for the [[chest|chest (API)]] API.

***