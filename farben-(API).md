Farben is an API that is loaded by [[advitem|advitem (API)]], and means "colors" in German ([[Wergat|https://github.com/wergat]]'s mother tongue). As the name states, Farben handles the usage of colors in Minecraft's native color system.

### Function List
* [[getFCCodeByOfficialName|farben (API)#farbengetfccodebyofficialname]]
* [[qColorToCCColor|farben (API)#farbenqcolortocccolor]]
* [[inspectColor|farben (API)#farbeninspectcolor]]
* [[SS|farben (API)#ss]]



***

### ``farben.getFCCodeByOfficialName()``
**Arguments**: [String]
* String: The name of a color in Minecraft's color system, such as "Black" or "Aqua".  
  
**Returns**: [String]  
* String: The code of a color, such as "§0" or "§7".

***  
### ``farben.qColorToCCColor()``  
**Arguments**: [String]
* String: The code of a color, such as "§0" or "§7".  

**Returns**: [Number]  
* Number: A color from the colors API, such as 512 for cyan.

***  
### ``farben.inspectColor()``
**Arguments**: [Number]
* String: A hexadecimal color converted to decimal, such as 16777215 ("FFFFFF" in hexadecimal, or white).  

**Returns**: [String]  
* Number: A description of the color, such as "Really bright gray".

***  
### ``SS()``
**Arguments**: [String/Number]
* String/Number: Anything.  

**Returns**: [String]  
* Number: The input with a "§" at the start.  

***  