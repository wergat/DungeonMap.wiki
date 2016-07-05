The thread API offers thread-like functionality. It can be used to run multiple function at the same time*, but unlike the parallel API, functions can be added and threads can be killed without a problem. Also its fully integrated into the DCORE API's, and required by some API's and programs. In the background, the processing is actually pretty simple. It keeps a list of all functions, starts running one function after another. If one function is done, the next one is started. This works a lot like the parallel API, but it does never stop running. To start the API, you only need to call the function `thread.run()` after all of your code and it will work. You can also add threads with threads, no problem.


### Function List
* [[getThreads|thread (API)#threadgetthreads]]
* [[add|thread (API)#threadadd]]
* [[getThreadByID|thread (API)#threadgetthreadbyid]]
* [[getLivingThreads|thread (API)#getLivingThreads]]
* [[kill|thread (API)#kill]]
* [[run|thread (API)#run]]


***
### ``thread.getThreads()``  
**Arguments**: \[nil\]  
**Returns**: \[table\]    
This function returns all threads inside an array list. Each list entry contains the following informations:
`{["data"],["name"],["status"]}`. `Name` is the name of the thread set at the initiation. `Status` is the current state of the process. See [Coroutine (API) on the CC Wiki](http://www.computercraft.info/wiki/Coroutine_(API)) for more informations about the states of coroutines.

***
### ``thread.add()``  
**Arguments**: \[function|name\] (function to be used as the thread, name of thread)  
**Returns**: \[number\] (number of threads)  
Adds a thread with the name specified that calls the function given.

***  