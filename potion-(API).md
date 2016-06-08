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
**Arguments**: [integer|integer] (power, seed)  
**Returns**: [table|integer] (NBT of potion, cost of potion)  
Generates a randomized potion with the level of the potion (power) and an optional random seed.

***
### ``potion.generateDropPotion()``  
**Arguments**: [integer|integer] (power, seed)  
**Returns**: [table|string|integer] (NBT of potion, name of potion, damage of potion)
Generates a randomized potion like [[potion.generatePotionItem||potion (API)#potiongeneratepotionitem]] but parses it to add the cost into the lore, save Price and Seed into the NBT, and returns the name & data value (for /give) as well.

***  
### ``potion.getPotionTableByID()``
**Arguments**: []  
**Returns**: [] 
### ``potion.getRandomPotionColor()``
**Arguments**: []  
**Returns**: [] 
### ``potion.getPotionDVByPid()``
**Arguments**: []  
**Returns**: []  
***  
### `'potion.getPotionDVByEffectID()``
**Arguments**: []  
**Returns**: []  
***  
### ``potion.prefixOrSuffixName()``
**Arguments**: []  
**Returns**: []  
***  
### ``potion.getPotionForChest()``
**Arguments**: []  
**Returns**: []  
***