# Logger
The logger used in this project is a small script found in *game/assets/logger*. It has basic functionality for logging 4 types of information: info, debug, warning, error. The log is saved to a file, and one can turn on printing to console as well.

## Setup and access
* *logger.gd* is loaded into the tree by using [AutoLoad](http://docs.godotengine.org/en/stable/learning/step_by_step/singletons_autoload.html)
* Access the logger with `get_node("/root/logger")`.
* The log is saved to *res://log.log*. Note that in production this corresponds to the same folder as the executable.

## Options
Options can be set in *logger.gd* or by using `get_node("/root/logger")` and the appropriate function.
* `set_debug(true)` enables the logging of DEBUG information, which by default is disabled
* `set_print(true)` enables logging to be printed to console, which by default is disabled

## Logging functions
All functions can be called by using `get_node("/root/logger").FUNCTION(s)` where *s* is a string and *FUNCTION* is one of the following functions:
* `log_info(s)`
* `log_warning(s)`
* `log_debug(s)`
* `log_error(s)`

## Entering and exiting the tree
As *logger.gd* is loaded into the tree the following code is executed to open the log-file.
```gdscript
file = File.new()
file.open("res://log.log", File.WRITE)
if file != null:
	log_info("Init...")
```

As Godot is shutting down the function *_exit_tree()* is called in all connected nodes, and in *logger.gd* it is implemented to close the log-file.
```gdscript
func _exit_tree():
	log_info("Quit...")
	file.close()
```

## Tests
When using [GUT](https://github.com/bitwes/Gut) to test the project it is very important to load *logger.gd* into the tree (if you don't the errors will crash GUT). When getting a scene/script to test it should be sufficient to use the function *add_child()* to add the node to the tree and AutoLoad should take care of the rest. Example:
```gdscript
var level = load("res://assets/levels/Level1.tscn").instance()
func prerun_setup():
	get_tree().get_root().add_child(level)
	get_node("/root/logger").set_print(false)
```