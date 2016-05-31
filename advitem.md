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
* [[Tutorial on how to use the Advitem API|Advitem-tutorial]]
* Part 2
* [[How mod a function|Modding Tutorial #2]]

***

### ``advitem.newItem()``
Creates a new Item using some inputs. This is the main function of this API you will be using.  

**Arguments**: [String|Table]  
* String: Type of item, see itemTypes for more information.  
* Table: Various table indexes can be used as input.  
  `` itemType ``: Type of the item, just like the string input.  
  `` rarity ``: Rarity of the item, see further below.  
  `` rarityMinLevel ``: Minimum rarity of the item, higher values will be randomized.  
  `` attributes ``: Set some attributes like enchantments and attribute modifiers yourself.  
  `` itemLevel ``: Higher value -> Higher item value.  
  `` itemTier ``: Tier of the item, look this up in items.  

**Returns**: [Item Object]

***
### ``advitem.getRarityColor()``  
**Arguments**: []  
**Returns**: []  
***  
### ``advitem.getRarityLevelOfItem()``
**Arguments**: []  
**Returns**: [] 
### ``advitem.getEnchantmentForItem()``
**Arguments**: []  
**Returns**: [] 
### ``advitem.registerWeapon()``
**Arguments**: []  
**Returns**: []  
***  
### ``advitem.registerArmor()``
**Arguments**: []  
**Returns**: []  
***  
### ``advitem.registerAttribute()``
**Arguments**: []  
**Returns**: []  
***  
### ``advitem.getAttribute()``
**Arguments**: []  
**Returns**: []  
***  
### ``advitem.getAttributeForItem()``
**Arguments**: []  
**Returns**: []  
***  
### ``advitem.registerAttributeType()``
**Arguments**: []  
**Returns**: []  
***  
### ``advitem.getEquipmentForChest()``
**Arguments**: []  
**Returns**: []  
***  