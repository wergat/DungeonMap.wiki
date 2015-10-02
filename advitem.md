Advitem is an API designed to randomize the creation of armor and weapons with enchantments and currency value.
Advitem can be used in /give commands, villagers, chests, and anything else that uses the standard JSON tag syntax.

In this tutorial, we'll create a sample program in the root directory ("/") that requires and uses Advitem.
First of all, we need to load dcore (nothing works without it) and request Advitem. Put these lines at the start of your program:

```lua
os.loadAPI(":dungeon/apis/dcore")
dcore.requireAPI("advitem")
```

Good, now we can call functions from Advitem.
To use Advitem, you must first create the actual item. You can do this like:

```lua
local tagtable, more = advitem.getEquipment(200,nil,"player")
```

The first parameter is the difficulty; how good it is. 200 is pretty good; we're talking about enchanted diamond.

The second parameter is the type, which we leave nil to generate it randomly.

The third parameter is the mob type, which is "player" to say that this armor is designed for people like me and you.

The fourth parameter is some debug stuff which we can just leave alone, so that isn't defined.

More contains some extra tidbits that aren't helpful at all. Tagtable is where we get everything.
We need to create a /give with this info. First of all, we need the ID. Thankfully, advitem supplies this for us: tagtable.id. Start your command like so:

```lua
local command = "/give @p " ..  tagtable.id .. " 1 0 "
```

After we set the ID, the count, and the data value (which is not provided, since it is useless), we need the datatag.

As always, Advitem defines the datatag for us as tagtable.tag. Unfortunately, it's not a string, it's a table.
Thankfully, dcore (we included this in the first line of our program) supplies a function to convert tables given by APIs into a string: dcore.getNBTStringFromTable.
So, using this function, we can add the last tidbit to our command:

```lua
command = command .. dcore.getNBTStringFromTable(tagtable.tag)
```

After this, you can run your command using commands.exec.

```lua
commands.exec(command)
```

Your program should look like this:
```lua
os.loadAPI(":dungeon/apis/dcore")
dcore.requireAPI("advitem")
local tagtable, more = advitem.getEquipment(200,nil,"player")
local command = "/give @p " .. tagtable.id .. " 1 0 "
command = command .. dcore.getNBTStringFromTable(tagtable.tag)
commands.exec(command)
```

A randomized piece of equipment should appear in your inventory after running it. If it does, congratulations, your program works! If not, then your installation is probably messed up or you forgot a space in the command variable.