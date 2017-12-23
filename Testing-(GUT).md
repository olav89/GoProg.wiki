# Godot Unit Testing (GUT)
For information about using GUT visit [GUT on github.](https://github.com/bitwes/Gut)
This page is not a tutorial for GUT, but rather a demonstration of how it was used in this project.

# Setup
Testing can be done by loading full scenes, and doing that solves problems with dependencies to AutoLoaded scripts like the logger-script. Loading a scene to test parts of it is done with `var my_scene = load("res://assets/some_folder/scene.tscn").instance()`. Additionally the scene is added to the tree in `prerun_setup()` with `get_tree().get_root().add_child(my_scene)`.

Adding scenes like this allows us to load entire levels and test select parts of them.

To run the tests open the game in Godot, select *Play custom scene* and open *tests/tests.tscn*. You can run either a single test-script, or run all at once. 

# Unit testing
Unit tests are located in *test/unit/*

## Collision testing
Nodes with more complex collision properties are tested to ensure that all collisions are working as intended. An example of this is the PC, which has 3 collision shapes:
```gdscript
func test_is_pc():
	assert_true(pc.is_pc(pc.get_node("PC/Screen/col")), "Collision with screen")
	assert_true(pc.is_pc(pc.get_node("PC/PC/col")), "Collision with chassis")
	assert_true(pc.is_pc(pc.get_node("PC/Keyboard/col")), "Collision with keyboard")
```
## Logic testing
In scripts with more complex functions tests are written to test the logic.

The central logic class to test in GoProg is *execute/execute.gd* as it modifies player code to make it executable. Tests for this script should be self-explanatory, but note that the parser comes from the Godot source code itself so its tests are only to ensure that the binding works properly.

# State testing
State tests are located in *test/state/*

When loading an entire level it is possible to simulate a player by calling functions and check that things progress as planned. 

State testing is used to test if levels can be completed. This is done by entering code that should complete the level and then checking if the level has been completed. These tests take a long time to run if you have many levels as you have to wait for yields for most custom functions.
```gdscript
func test_win():
        # code that should complete the level
	var code = """invert_gravity_room()
angle_cannon(6)
fire_cannon()"""
	level.get_node(level.PATH_PC).get_screen().set_editor_text(code) # enter the code into editor
	get_node("/root/execute").execute_code() # execute code
	yield(yield_for(8), YIELD) # wait for code to finish executing
	assert_true(level.is_won()) # check if level has been completed
```