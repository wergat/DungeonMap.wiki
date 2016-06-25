Dcore is the basic API that every single API, program, and mod runs off of. Every single script in this map loads dcore/needs to load dcore, meaning that every single function in this API is available to all mods & scripts.

### Function List
* [[print_log|dcore (API)#dcoreprint_log]]
* [[requireAPI|dcore (API)#dcorerequireapi]]
* [[Error|dcore (API)#dcoreerror]]
* [[Warning|dcore (API)#dcorewarning]]
* [[loadSimilarApis|dcore (API)#dcoreloadsimilarapis]]
* [[runFileInAllMods|dcore (API)#dcorerunfileinallmods]]
* [[checkForNewMessage|dcore (API)#dcorecheckfornewmessage]]
* [[openChannel|dcore (API)#dcoreopenchannel]]
* [[send|dcore (API)#dcoresend]]
* [[getEngineVersion|dcore (API)#dcoregetengineversion]]
* [[getBuild|dcore (API)#dcoregetbuild]]
* [[version|dcore (API)#dcoreversion]]
* [[getNBTStringFromTable|dcore (API)#dcoregetnbtstringfromtable]]
* [[convertTableToNBT|dcore (API)#dcoreconverttabletonbt]]
* [[convertNBTtoTable|dcore (API)#dcoreconvertnbttotable]]
* [[convertNBTToTable|dcore (API)#dcoreconvertnbttotable]]


***
### ``dcore.print_log()``  
**Arguments**: \[string|string\] (file, text)  
**Returns**: [nil]  
Writes text in the logs folder with the name file.

***
### ``dcore.requireAPI()``  
**Arguments**: \[string|string|...\] (all the APIs that are to be required in dcore/apis)  
**Returns**: [nil]  
Loads the APIs stated that are in the folder dcore/apis for usage.
 
***  
### ``dcore.isModEnabled()``
**Arguments**: \[string\] (API to check if enabled or not)  
**Returns**: [boolean/nil]  
Checks if a mod is enabled, or returns nil if it does not exist.

***
### ``dcore.Error()``
**Arguments**: \[string|number\] (error message, level of error)  
**Returns**: \[nil\]  
Causes an error message in the log.

***
### ``dcore.Warning()``
**Arguments**: \[string\] (text)  
**Returns**: \[nil\]  
Causes a warning message in the log.

***  
### ``dcore.loadSimilarApis()``
**Arguments**: \[string\] (API name)  
**Returns**: \[nil\]  
Loads the API name given as the argument from all mods. For example, dcore.loadSimilarApis("advitem") will load the one from Sets & Settlers and other any mods that modify advitem.

***  
### ``dcore.runFileInAllMods()``
**Arguments**: \[string\] (file name)  
**Returns**: \[nil\]  
Runs a file that is in all mods in the event folder. For example, dcore.runFileInAllMods("boot") could run SaS/event/boot.

***  
### ``dcore.checkForNewMessage()``
**Arguments**: \[nil\]  
**Returns**: \[nil\]  
Checks for a new modem message directed at dcore.

***  
### ``dcore.openChannel()``
**Arguments**: \[number\] (channel)  
**Returns**: \[nil\]  
Opens the channel specified for all modems.

***  
### ``dcore.send()``
**Arguments**: \[number|number|string|string\] (channel, reply channel, message, target)  
**Returns**: [nil]  
Sends a message with the parameters given.

***  
### ``dcore.getEngineVersion()``
**Arguments**: \[nil\]  
**Returns**: [number]  
Returns the engine version.

***
### ``dcore.getBuild()``
**Arguments**: \[nil\]  
**Returns**: [number]  
Returns the dcore build.

***
### ``dcore.version()``
**Arguments**: \[nil\]  
**Returns**: \[string\]  
Returns the version of the current dcore build.

***
### ``dcore.getNBTStringFromTable()``
**Arguments**: \[table\] (nbt table)  
**Returns**: \[string\]  
Turns a table with data into a string suitable for Minecraft commands.

***
### ``dcore.convertTableToNBT()``
**Arguments**: \[table\] (nbt table)  
**Returns**: \[string\]  
See [[getNBTStringFromTable|dcore (API)#dcoregetnbtstringfromtable]].

***
### ``dcore.convertNBTtoTable()``
**Arguments**: \[string\] (nbt string)  
**Returns**: \[table\]  
Turns a string suitable for Minecraft commands and turns it into a table.

***
### ``dcore.convertNBTToTable()``
**Arguments**: \[string\] (nbt string)  
**Returns**: \[table\]  
See [[convertNBTtoTable|dcore (API)#dcoreconvertnbttotable]].

***