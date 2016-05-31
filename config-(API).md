This API loads settings from a corgi file. It is being loaded by the [[dcore API|dcore (API)]], and thus always included.

### Function List
* [[setDefault|config (API)#configsetDefault()]]
* [[restoreDefault|config (API)#configrestoreDefault]]
* [[softInit|config (API)#configsoftInit]]
* [[conditionalSet|config (API)#configconditionalSet]]
* [[get|config (API)#configget]]
* [[set|config (API)#configset]]
* [[load|config (API)#configload]]
* [[save|config (API)#configsave]]



***
### ``config.setDefault()``  
**Arguments**: \[string,any\] (key,value)  
**Returns**: nothing  
This function sets a default for the setting **key** to the value **any**

***
### ``config.restoreDefault()``  
**Arguments**: none  
**Returns**: nothing  
This function restores the current settings back to default.

***
### ``config.softInit()``  
**Arguments**: \[string,any\] (key,value)  
**Returns**: [any]  
Changes the default of setting **key** to any, then sets the value of setting **key** to **value** if not set already. It will return the current value of the setting **key**

***
### ``config.conditionalSet()``  
**Arguments**: \[string,any\] (key,value)  
**Returns**: [any]  
Changes the value of setting **key**, but only if it has not been set already.
Returns the value of the setting **key**.


***
### ``config.get()``  
**Arguments**: \[string\] (key) 
**Returns**: [any]  

***
### ``config.set()``  
**Arguments**: \[string,any\] (key,value)   
**Returns**: []

***
### ``config.load()``  
**Arguments**: []  
**Returns**: []  

***
### ``config.save()``  
**Arguments**: []  
**Returns**: []  