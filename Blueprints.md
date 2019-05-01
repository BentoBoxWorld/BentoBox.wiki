THIS PAGE IS CURRENTLY UNDER REWORK.

***

# Schems - BSkyBlock's built in proprietary schematics
Schems are a simple a quick way to make your own custom starter islands inside the game.

Schems are like WorldGuard schematics but **not** compatible. If you want to use schematics, you'll need to use an add-on like FAWE-Addon. 

## Operation
The basic flow for making a custom island:

1. Create a bounding box by setting two positions at opposite corners of the box - set pos1 and pos2
2. Copy the contents of the box to the clipboard
3. Save the contents to "island", "nether-island" or "end-island" to replace the standard islands - you will be asked to confirm the overwriting.

## Commands
The commands are almost the same as WorldGuard schematic commands. You must be Op or an admin with permissions to use schems. 

* /bsb schem pos1 - set one corner of the bounding box to the position of your player
* /bsb schem pos2 - set the other corner
* /bsb schem copy - copy the blocks and entities inside the box to the clipboard
* /bsb schem paste - paste the clipboard to your location
* /bsb schem save <name> - saves the clipboard to a file (appends a .schem suffix)
* /bsb schem load <name> - load a schem file (do not append the .schem suffix)

For AcidIsland, use /acid instead of /bsb.