# Godot Unit Testing (GUT)
For information about using GUT visit [GUT on github.](https://github.com/bitwes/Gut)
This page is not a tutorial for GUT, but rather a demonstration of how it was used in this project.

# Setup
Testing can be done by loading full scenes, and doing that solves problems with dependencies to AutoLoaded scripts like the logger-script. Loading a scene to test parts of it is done with `var my_scene = load("res://assets/some_folder/scene.tscn").instance()`. Additionally the scene is added to the tree in `prerun_setup()` with `get_tree().get_root().add_child(my_scene)`.

Adding scenes like this allows us to load entire levels and test select parts of them.

To run the tests open the game in Godot, select *Play custom scene* and open *tests/tests.tscn*. You can run either a single test-script, or run all at once.

# Unit testing

## Collision testing
Nodes with more complex collision properties are tested to ensure that all collisions are working as intended. An example of this is the PC, which has 3 collision shapes:
```gdscript
func test_is_pc():
	assert_true(pc.is_pc(pc.get_node("PC/Screen/col")), "Collision with screen")
	assert_true(pc.is_pc(pc.get_node("PC/PC/col")), "Collision with chassis")
	assert_true(pc.is_pc(pc.get_node("PC/Keyboard/col")), "Collision with keyboard")
```
## Logic testing
In scripts with more complex functions (for example *assets/execute/execute.gd*) tests are written for each function to ensure that things are working as intended.

# State testing
When loading an entire level it is possible to simulate a player by calling functions and check that things progress as planned.