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
Changes the default of setting **string** to any, then sets the value of setting **string** to any if not set already. It will return the current value of the setting **setting**

***
### ``config.conditionalSet()``  
**Arguments**: []  
**Returns**: []  

***
### ``config.get()``  
**Arguments**: []  
**Returns**: []  

***
### ``config.set()``  
**Arguments**: []  
**Returns**: []

***
### ``config.load()``  
**Arguments**: []  
**Returns**: []  

***
### ``config.save()``  
**Arguments**: []  
**Returns**: []  