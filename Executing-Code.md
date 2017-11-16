# Setup
The ingame editor is a [TextEdit](http://docs.godotengine.org/en/stable/classes/class_textedit.html) node which allows players to write code of their own, and edit code already placed in it.

Several help buttons are placed in a grid besides the editor, and clicking a button provides the player with a popup describing function usage.

The player presses a key to activate the code, which then sends a signal to all members of `execute_code_group`.

# Scripting

## Basic process
1. The player presses the key to activate his or her code
2. `execute_code()` is called in all members of `execute_code_group`

In most cases the only member of the group is `defaultenvironment.tscn` which does the following when `execute_code()` is called:
1. The `PCScreen` scene provides all the code from the editor
2. `make_func_names()` finds functions the player has written and saves the names for later matching
3. `match_code()` is ran on each line of code to match it to known code (functions, variables, if-sentences, ..). If a match is made, paths and yields are added to make the code executable.
4. `make_function()` is ran to separate the players functions from the rest of the code, which is put in the function `eval()`
5. `run_script()` creates a child node, adds the script to it and runs the `eval()` function.

## Paths and yielding
The custom functions that players will use are kept in `defaultenvironment.gd`, so when called by the player the code must have its path modified. This is done in the `match_code()` function:
```gdscript
line.replace("invert_gravity", "%s.invert_gravity" % parent)
```
Some functions have effects that takes time to finish, for example moving a crate in a direction, and we don't want the next line of code to execute until the function effect has ended. [Yielding](http://docs.godotengine.org/en/stable/learning/scripting/gdscript/gdscript_basics.html#coroutines) allows us to pause the script until a certain signal is emitted. Yields are also added in the `match_code()` function:
```gdscript
"yield(%s, \"gravity_finished\") \n" % parent
```
As an example the output when the player types `invert_gravity_room()` in the editor is:
```gdscript
get_parent().invert_gravity_room()
yield(get_parent(), "gravity_finished") 
```
## Matching and error checking
Matching is done in a simple manner with the function `match()` from [String](http://docs.godotengine.org/en/stable/classes/class_string.html#class-string-match)

While not as powerful as [regular expressions](http://docs.godotengine.org/en/stable/classes/class_regex.html) it works well enough in identifying different types of code. Regular expressions (or a parser) would on the other hand make error-checking and feedback to the player easier.

The function `match_code()` also has an optional parameter so one can check if code is matched. `fix_code()` triggers when the player presses the *Build* button, and if there are unmatched lines of code the player is notified of this in the area below the editor.