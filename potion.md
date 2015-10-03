The potion API is the sister of advitem, with the only exception being that it creates randomized potions instead.
Here's how to use it.

First of all, create a program in the root directory ("/") with these two lines:

```lua
os.loadAPI(":dungeon/apis/dcore")
dcore.requireAPI("potion")
```

Great, now we can call functions from the potion API.
First of all, we need to actually form our potion. Like advitem, this process is simple. Unlike advitem, the way to turn the result into a string isn't the same.

We need to use potion.ctnbt instead of dcore.getNBTStringFromTable.

potion.generateDropPotion has two parameters: Difficulty, and seed. We can leave seed alone to randomize it, but the difficulty is required. Like advitem, 200 is a pretty decent potion.

However, it returns three things: Parts, name, and damage. potion.ctnbt ignores damage, so we need to preserve that.

```lua
local parts,name,damage = potion.generateDropPotion(200)
local str = potion.ctnbt(parts,name)
```

Let's start creating our /give command, too. This time, we must use "potion" as the ID, since that's the ID for a potion.

The damage we preserved, so we can put that instead of 0.

```lua
local command = "/give @p potion 1 " .. damage .. " "
```

The "str" value we defined earlier contains the tag; except, we need to surround it with curly brackets.

```lua
command = command .. "{" .. str .. "}"
```

Finally, execute the command to retrieve your potion.

```lua
commands.exec(command)
```

All together, your program should contain this:

```lua
os.loadAPI(":dungeon/apis/dcore")
dcore.requireAPI("potion")
local parts,name,damage = potion.generateDropPotion(200)
local str = potion.ctnbt(parts,name)
local command = "/give @p potion 1 " .. damage .. " "
command = command .. "{" .. str .. "}"
commands.exec(command)
```

A potion should appear in your inventory, that looks something like this:

![Randomized named potion.](https://i.gyazo.com/14ec00120f6f23fca6477a1b10f622ab.png)

You can see it has both positive and negative effects, aswell as a fancy randomized name.
