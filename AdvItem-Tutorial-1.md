Be sure to know the basics about the DungeonMap APIs, before you start with this tutorial.
Advitem, at it's core, is very simple and easy to use. Advitem & it's sisters APIs are all based off of objects.
To start with Advitem, you must create a table with the arguments you want to use. These include itemType, rarity, etc. See [[advitem|advitem]] for more information. For this example, we'll just use a basic table only giving the level and not anything else. Nest these arguments in the function [[advitem.newItem()|advitem#advitemnewitem]]

```lua
local arguments = {itemLevel = 5}
```