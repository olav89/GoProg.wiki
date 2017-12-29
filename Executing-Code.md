# Setup
The ingame editor is a [TextEdit](http://docs.godotengine.org/en/stable/classes/class_textedit.html) node which allows players to write code of their own, and edit code already placed in it. Several help buttons are placed in a grid besides the editor, and clicking a button provides the player with information about useable functions.

There are two ways to attempt activating the editor code: pressing F or using the *Execute* button in the PC screen. Both these options calls *assets/execute/execute.gd* which will start the execution (if the cooldown on execution has run out).

Several scripts are working to execute the code:
* *assets/levels_assets/defaultenvironment.gd* - inherited by each level
* *assets/execute/execute.gd* - loaded by AutoLoad (global script)
* and any scripts belonging to objects used in the code execution

The basic process of executing code is illustrated by this diagram:
![code-execution](https://github.com/olav89/GoProg/blob/master/doc/code-execution.bmp)

# Scripting

## Level node
When signaling a group in Godot you call on a function belonging to members of the group, for executing code the function is named `execute_code()` and does the following:
1. Get all the editor text lines in an array
2. Send the array to the execute node function `make_executable()` and save the returned script
3. Finally call the function `run_script()`

`run_script()` creates a child node of the level node, attaches the script to the child node and then runs the function `eval()`. Note: the `eval()` function is not a built in evaluation function, but a function made to hold most of the code written by players.

### Custom functions
To make things easy for the players they are given custom functions to use without worrying too much about how they work. These custom functions are placed in the *defaultenvironment.gd* script.
Example:
```gdscript
func move_crate_left(dist=0):
	if PATH_CRATE == null:
		get_node("/root/logger").log_warning("Attempted to use Crate when not defined in defaultenvironment.gd")
	else:
		get_node(PATH_CRATE).set_target(Vector3(0,0,dist))
```

## Execute node
The *execute node* does several things to make the player script executable:
1. Find all function names in the script for later matching
2. Find matches for custom functions.
3. Add paths and yields (explained below) to custom functions.
4. Construct functions where player-made functions are left alone and everything else is put inside `func eval()`, as well as adding yields and emits for function calls for pacing of the execution.
5. Return the prepared script

When players want to build their code, and when they execute code, a parser object is created and parses the code to check for errors.

### Custom functions
The custom functions that players will use are kept in the *level node*, the parent node of the node that runs the script. Hence all custom function calls must be edited to call the parent.

Some functions have effects that takes time to finish, for example moving a crate in a direction, and we don't want the next line of code to execute until the function effect has ended. [Yielding](http://docs.godotengine.org/en/stable/learning/scripting/gdscript/gdscript_basics.html#coroutines) allows us to pause the script until a certain signal is emitted.

Yielding can be done as easily as defining `signal some_signal` in the script of whatever object is being manipulated, and then call `emit_signal("some_signal")` when the manipulation is done.

As an example the output when the player types `invert_gravity_room()` in the editor is:
```gdscript
get_parent().invert_gravity_room()
yield(get_parent(), "gravity_finished")
```
To set up custom functions edit the variable *custom_functions* in *defaultenvironment.gd*:
```gdscript
var custom_functions = [
[
	["*invert_gravity_room()*","*invert_gravity_player()*"],
	["invert_gravity", "%s.invert_gravity" % parent],
	["yield(%s, \"gravity_finished\")" % parent]
],
...
```
* The first array contains the different possible matches for a custom function (in this case we are checking for two functions at a time). Matching is done by [`match()`](http://docs.godotengine.org/en/stable/classes/class_string.html#class-string-match)
* The second array contains two strings that is used as input for the function [`replace()`](http://docs.godotengine.org/en/stable/classes/class_string.html#class-string-replace)
* The third array contains one string, which is the yield that must be added for some functions

### Help Buttons
To add help buttons access *levels_assets/help_buttons.gd*. This file is not a script file, but has the extension .gd to be visible in Godot.

Format:
```
main_title
<<One line for category button label>>
main_desc
<<One line for category description>>
title
<<One line for button label>>
paste
<<One or more lines of code>>
<<repeat title and paste for all buttons>>
```