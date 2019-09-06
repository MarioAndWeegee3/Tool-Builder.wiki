**_The Gripping Station does not have a GUI!_**
# Usage
## Basic
Use the Gripping Station with:
* A tool to insert it
    * This only works with Tool Builder tools
* Leather to insert; the block accepts up to a stack.

Use while sneaking to get the items in the station's inventory.
## Automated
Hoppers (or any other means of automation) can insert:
* Tools into the Sides
* Leather into the Top

Hoppers (or any other means of automation) can extract tools from the Bottom
# Crafting
Craft in this pattern:
````
sss
rwr
www
````
Where:
* `s` is `minecraft:smooth_stone`
* `w` is `#minecraft:planks`
* `r` is `minecraft:redstone`
# Internal
Slots:
* Slot 0 is for Tool Builder tools (any item that implements `BuiltTool`).
* Slot 1 is for leather. This slot only accepts `minecraft:leather`.
* Slot 2 is for the result tool.

If there is a Tool Builder tool (that is not gripped) in slot 0, and enough leather in slot 1, the block will make a new tool with the same material and data, but the handle is gripped. This new tool is placed in slot 2. The tool in slot 1 is deleted, and the correct amount of leather is removed from slot 1.

If the tool in slot 0 is gripped, it will be moved to slot 2.