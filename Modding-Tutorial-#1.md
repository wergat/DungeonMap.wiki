All mods have the ability to add functions to existing APIs. Here's how.

To add a mod, all you have to do is to create a new folder in the `mods/` folder.
This folder should be named after some unique name for your mod. You can change the displayed name in a config file that gets put into this folder, you can read about that here.

First of all, in your example mod's folder, create a file with the name of the API you wish to modify, such as "advitem". You need to put this file into a apis folder inside your mod folder. The folder structure would look like this:
``` :dungeon/mods/MODNAME/apis/ ```.


As an example, put this code in your custom "advitem" file inside said folder.
```lua
function test()
    return "Hello, world!"
end
```

Now, you can make a program with these lines in the root directory ("/"):

```lua
os.loadAPI(":dungeon/apis/dcore")
dcore.requireAPI("advitem")
print(advitem.test())
```
and you'd see:

![Execution of example code.](https://i.gyazo.com/b9f296788df1afc14a5792727438a431.png)

This is because the code in our example mod was loaded alongside advitem, so we can execute "advitem.test()" defined in the example mod as if it was part of the actual API.
This means you can execute functions from the original advitem, as well as other mods loaded alongside advitem, without having to load it. Other APIs, such as "villager", do need to be loaded, however.