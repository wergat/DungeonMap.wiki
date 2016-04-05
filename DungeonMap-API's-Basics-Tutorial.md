This tutorial is about the setup, basics abou the DungeonMap APIS and modding.  
Be sure you have downloaded the API's and the development enviorment. If you have not done that, here is a tutorial for you.

***

To start, just make a new File in the root folder.  
Since you have installed the DevEnv., we can load up the core API with the native API laoder.  
```lua
 os.loadAPI(":dungeon/dcore/apis/dcore")
```
This loads up the core API, wich handles the other API's and contains some important functions.  
It also can load up the other API's you have installed.
```lua
 os.loadAPI("advitem")
```
