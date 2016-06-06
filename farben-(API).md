Farben is an API that is loaded by [[advitem|advitem (API)]], and means "colors" in German ([[Wergat|https://github.com/wergat]]'s mother tongue).

### Function List
* [[advitem|advitem (API)#advitemnewitem]]
* [[getRarityColor|advitem (API)#advitemgetraritycolor]]
* [[getRarityLevelOfItem|advitem (API)#advitemgetraritylevelofitem]]
* [[getEnchantmentForItem|advitem (API)#advitemgetenchantmentforitem]]
* [[registerWeapon|advitem (API)#advitemregisterweapon]]
* [[registerArmor|advitem (API)#advitemregisterarmor]]
* [[registerAttribute|advitem (API)#advitemregisterattribute]]
* [[getAttribute|advitem (API)#advitemgetattribute]]
* [[getAttributeForItem|advitem (API)#advitemgetattributeforitem]]
* [[registerAttributeType|advitem (API)#advitemregisterattributetype]]
* [[getEquipmentForChest|advitem (API)#advitemgetequipmentforchest]]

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