All mods have the ability to modify existing APIs. Here's how.

First of all, in your example mod's folder, create a file with the name of the API you wish to modify, such as "advitem".
As the first line of this "advitem", put

```lua
os.loadAPI(":dungeon/apis/dcore")
```

That line is essential to every DungeonMap file. Usually mods don't require it, as it's loaded by the program using that API, but it's good to be safe.
Now, you can write Lua code in your "advitem" file that is also loaded when a person requires advitem.
For example, put this code in your "advitem" file.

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