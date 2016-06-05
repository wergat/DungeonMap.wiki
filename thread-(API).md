The thread API offers thread-like functionality. It can be used to run multiple function at the same time*, but unlike the parallel API, functions can be added and threads can be killed without a problem. Also its fully integrated into the DCORE API's, and required by some API's and programs. In the background, the processing is actually pretty simple. It keeps a list of all functions, starts running one function after another. If one function is done, the next one is started. This works a lot like the parallel API, but it does never stop running. To start the API, you only need to call the function `thread.run()` after all of your code and it will work. You can also add threads with threads, no problem.


### Function List
* [[getThreads|thread (API)#threadgetThreads()]]
* [[add|thread (API)#threadadd()]]
* [[getThreadByID|thread (API)#threadgetThreadByID()]]
* [[getLivingThreads|thread (API)#getLivingThreads()]]
* [[kill|thread (API)#kill()]]
* [[run|thread (API)#run()]]


***
### ``thread.getThreads()``  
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