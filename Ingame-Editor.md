# Setup
The ingame editor is a [TextEdit](http://docs.godotengine.org/en/stable/classes/class_textedit.html) node which allows players to write code of their own, and edit code already placed in it.

Several buttons are placed in a grid besides the editor, and clicking a button provides the player with a popup describing function usage.

# Scripting

## Basic Description
Getting the lines from the editor is done line by line, appending an empty string on lines with no text for usage in helping players know which lines of their code needs fixing.
```gdscript
func get_editor_text():
	var res = []
	var count = get_node(PATH_EDITOR).get_line_count()
	for i in range(count):
		var line = get_node(PATH_EDITOR).get_line(i)
		if line.length() > 0:
			res.append(line)
		else:
			res.append("")
	return res
```
The following code executes when the player is ready to execute his or her code:
```gdscript
        var eval_array = pc_node.get_screen().get_editor_text()
	var eval_str = ""
	for line in eval_array:
		eval_str += add_path_and_yield(line) 
	eval_str = make_function(eval_str)
	run_script(eval_str)
```
* `eval_array` is the result of `get_editor_text()` described above
* `eval_str` is the string where the players code will be modified to be ready for execution
* `eval_str += add_path_and_yield(line)` adds paths where needed, as well as adding lines for [yielding](http://docs.godotengine.org/en/stable/learning/scripting/gdscript/gdscript_basics.html#coroutines)
* an example of this is running the code-line `move_crate_left()` through this function, with the result being:
```gdscript
	 get_parent().move_crate_left()
	 yield(get_node("../" + get_parent().PATH_CRATE), "finished" ) 
```
* `eval_str = make_function(eval_str)` takes the modified (almost runnable) code and separates functions from statements before packing all statements into a function named `eval()` and returning the entire code ready to run
* `run_script(eval_str)` adds the modified string as the source code for an object and runs the `èval()` function:
```gdscript
func run_script(input):
	var script = GDScript.new()
	script.set_source_code(input)
	script.reload() 
	
	if eval_node == null:
		eval_node = Node.new()
		add_child(eval_node)
	eval_node.set_script(script)
	eval_node.eval()
```

## Method