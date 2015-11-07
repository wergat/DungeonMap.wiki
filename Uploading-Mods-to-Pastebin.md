The system used to place mods on Pastebin for user installation can be complicated at time, but it's fairly basic.

Essentially, it's just a bundle of tables. 

First of all, you need to install [Compress](http://www.computercraft.info/forums2/index.php?/topic/22587-compress-transform-a-folder-structure-into-a-single-self-extracting-file/), a great tool by Creator designed to fit entire directories into a file.

![pastebin get 1rQJ9wC7 Compress](https://i.gyazo.com/ca320b908427186aa8e51b9491ad01ce.png)

Assuming you've already placed your mod inside the mods folder, use the Compress command to pack it up in one file. We'll call the file it packs to "x.pkg", like so:

![Compress dungeon/mods/BossesAndBards x.pkg](https://i.gyazo.com/250f0240ed06e91259d5114007627565.png)

Go ahead and upload "x.pkg" to pastebin, and keep safe the code it gives you, so you can make your mod.info.

![pastebin put x.pkg](https://i.gyazo.com/12c8d750257f06e91c8b53d81606a2e2.png)

By this point, you'll need to create your mod.info file. Handily enough, there's a small program that makes it a little easier to do the job. Type "dungeon/dev/minfCreator", and press enter.

The program will ask you for some parameters, such as your name and the pastebin code you got earlier. If it asks what release it is, say "1", as this is your first release. Increment it to 2, 3, and so on as you update the mod.

When it asks you if you want to upload it to pastebin, type "n".

![Making mod.info](https://i.gyazo.com/b749f8b22be1d02ca3dcd4a9882d3a7f.png)

Open a file browser and navigate to your minecraft installation, saves, your world, computer, and the PC ID. Edit mod.info with any text editor you have.

![File browser](https://i.gyazo.com/5b4f73c089d6dc46a163fc02edefa769.png)

In your text editor, highlight the entire content (ctrl + A or command + A), copy it (ctrl + C or command + C), and upload it to pastebin.

![Uploading to Pastebin](https://i.gyazo.com/d807bb150a1be653a71271a2d623d9e6.png)

Take note of the string of text after pastebin.com, and distribute that.

![URL](https://i.gyazo.com/190f8b5dcf8d46780fc3db3c37951e1b.png)

When you update your mod, follow the steps until you upload the compressed file to pastebin. Edit your mod.info to change the "install_file" part to the new pastebin code.

![Changing install_file](https://i.gyazo.com/bb82f068b20ea0a72e7a87ff75b612f8.png)

You can now run dungeon/install_mod, and copy in your pastebin code, and install your mod.

![Installing a mod](https://i.gyazo.com/2141c9400b3e64dc68dfff6f4df182a6.png)