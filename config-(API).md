This API loads settings from a config file. It is being loaded by the [[dcore API|dcore (API)]], and thus always included. The way this API works, is that you set all the settings when you API is loaded in case it is the first time the config is loaded. While doing this the defaults should be set, too. Then the function in your API can set/get the options. Don't forget to save the options after setting a bunch of them, so they get saved to a file.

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
This function restores the current settings back to default. All changes are being overwritten.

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
Returns the value of the setting **key**.

***
### ``config.set()``  
**Arguments**: \[string,any\] (key,value)   
**Returns**: nothing  
Sets the value of setting **key** to **value**.


***
### ``config.load()``  
**Arguments**: none  
**Returns**: nothing  
Loads the saved config file into memory. All changes to the currently saved settings are overwritten. The file can be found at `:dungeon/dcore/config.cfg`.

***
### ``config.save()``  
**Arguments**: none  
**Returns**: nothing  
Saves the current settings to a file. The file can be found at `:dungeon/dcore/config.cfg`.