# Overview
The following diagram illustrates how levels are organized, script inheritance and global scripts.
![overview](https://github.com/olav89/GoProg/blob/master/doc/level-structure.bmp)

# defaultenvironment and creating levels
To make level creation quick, simple and minimize repeated code the scene *levels_assets/defaultenvironment.tscn* was made. This scene is added to each new level, and provides the following:
* [WorldEnvironment](http://docs.godotengine.org/en/stable/classes/class_worldenvironment.html) as a root node, set up to use Ambient Light for the level.
* Player-scene
* GUI-scene
* PC and Table-scenes
* The scene of the room itself, containing walls, floors and roof
* Lights
* Doors

*levels_assets/defaultenvironment.gd* is a script that is NOT connected to *levels_assets/defaultenvironment.tscn*, but extended by each levels script. Doing this makes each level require minimal scripting as many functions are so general they can be used for most levels.

Creating a level scene requires the following:
* Root: Spatial-node with script extending *defaultenvironment.gd*
  * *defaultenvironment.tscn* as a child node
  * any assets needed by the level can be added as child nodes

The minimal script required for the level node:
```gdscript
extends "res://assets/levels_assets/defaultenvironment.gd"

func _ready():
	run_setup()
```

Some variables can be set before running `run_setup()` in the level script:
* `journal_text` - the text displayed in the journal
* `editor_text` - the text displayed in editor (default is an empty editor)
* `set_help_buttons([Type1, Type2, ...])` - sets which help buttons are added to the PC Screen. Types are variables named `HELP_TYPE`, for example `HELP_CANNON`.
* Paths can be set for different assets in the level

# Overriding Functions
You can override the functions in *levels_assets/defaultenvironment.gd* by writing functions with the same name in the level script. Note that you can still call the original function in your script by using a dot (.) in front of the call.

Example:
```gdscript
func move_crate_left(dist=0):
	print("This is an example")
	.move_crate_left(dist)
```

# Custom functions
To learn about custom functions visit [this Wiki page](https://github.com/olav89/GoProg/wiki/Executing-Code)