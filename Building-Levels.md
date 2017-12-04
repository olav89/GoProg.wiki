# Nodes and Scenes

## Default Environment
*levels_assets/defaultenvironment.tscn* contains the basic parts of a level:
* [WorldEnvironment](http://docs.godotengine.org/en/stable/classes/class_worldenvironment.html) as a root node, set up to use Ambient Light for the level.
  * Player-scene
  * GUI-scene
  * PC and Table-scenes
  * The scene of the room itself, containing walls, floors and roof
  * Lights
  * Doors

## Creating a new level
When creating a new level the base structure is:
* Spatial-node named after the level
  * *defaultenvironment.tscn*
  * objects for the level

# Scripting

## Extending and attaching
*levels_assets/defaultenvironment.gd* extends the node-type *Spatial* (which you should use as the root node when creating new levels), and contains several helpful variables and functions. To use this script in a newly created level use `extends "res://assets/levels_assets/defaultenvironment.gd"` and attach your script to your *Spatial* node.

## Setting up variables
In the function `_ready()`, set paths and variables as needed before running `run_setup()`. Example:
```gdscript
func _ready():
	# setup variables
	PATH_CRATE = "Crate"
	journal_text = "This is a test level.\n"
	
	help_button_selection = [0, 1]
	
	# setup scripts
	run_setup()
```
The most common variables to change in `_ready()` are:
* *journal_text* - the text displayed in the journal
* *editor_text* - the text displayed in editor (default is an empty editor)
* *help_button_selection* - an array that decides which help buttons are available (corresponding to the order of help buttons in *execute/execute.gd*

## Overriding Functions
You override the functions in *defaultenvironment.gd* by writing functions with the same name in your new level-script.

Note that you can still call the overridden function in your script by using `.my_function()`.

Example:

*defaultenvironment.gd*:
```gdscript
func this_is_a_demonstration():
	get_node("/root/logger").log_debug("Demonstration from defaultenviroment.gd")
```
*Level1.gd*:
```gdscript
func this_is_a_demonstration():
	get_node("/root/logger").log_debug("Demonstration from Level1.gd")
	.this_is_a_demonstration()
```
Calling this function in *Level1.gd* will produce the output:
```gdscript
DEBUG:Demonstration from Level1.gd
DEBUG:Demonstration from defaultenviroment.gd
```
Removing `.this_is_a_demonstration()` gives the output:
```gdscript
DEBUG:Demonstration from Level1.gd
```