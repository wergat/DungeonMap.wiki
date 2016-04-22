The potion API is the sister of advitem, with the only exception being that it creates randomized potions instead.
Here's how to use it.

First of all, create a program in the root directory ("/") with these lines:

```lua
if dcore then
    os.loadAPI(":dungeon/apis/dcore")
end
dcore.requireAPI("potion")
```

Great, now we can call functions from the potion API.
First of all, we need to actually form our potion. TODO