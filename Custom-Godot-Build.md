# Why do a custom build?
The motivation for making a custom build of Godot was to gain access to the GDScript parser to use it for ingame code-validation. Godot can be compiled with [custom modules](http://docs.godotengine.org/en/stable/development/cpp/custom_modules_in_cpp.html) (or changes to the source code) written in C++. GDScript is a module in the engine, and to bind methods to GDScript a custom build was necessary.

# Compiling

Our custom version of Godot (based from 2.1.4-stable) can be found [**here**](https://github.com/olav89/godot/tree/bind-parser). 

**IMPORTANT: Make sure you use the branch bind-parser when compiling!** 

Official documentation for compiling is available [here for X11](http://docs.godotengine.org/en/stable/development/compiling/compiling_for_x11.html) and [here for Windows](http://docs.godotengine.org/en/stable/development/compiling/compiling_for_windows.html)

For compiling in Linux (after installing the required dependencies), open a terminal in the *godot* folder (cloned/downloaded from GitHub) and run the command:
```sh
scons platform=x11
```
* If you get compiler errors check that you are on the correct branch and try [cleaning](https://git-scm.com/docs/git-clean) the directory for files left from other branches.
* Note: scons has a recent update that means lots of python code gives errors (print requires parentheses) so you might have to roll back to an earlier version of scons(2.4.1)
* If compiling is successful you will get an executable version of Godot in the *bin* folder.

## Export Templates
To compile export templates see [here for X11](http://docs.godotengine.org/en/stable/development/compiling/compiling_for_x11.html#building-export-templates) and [here for Windows](http://docs.godotengine.org/en/stable/development/compiling/compiling_for_windows.html#creating-windows-export-templates)

Compiling export templates for X11 and Windows (64 bit) in Linux is done by running the commands:
```sh
scons platform=x11 tools=no target=release bits=64
scons platform=windows tools=no target=release bits=64
```
If successful, the templates will be created in the *bin* folder and can be used as custom release export templates in the editor.

# Changes to source code
## GDScript module
The GDScript source code is located in *godot/modules/gdscript/*. 

Changes in *register_types.cpp* and *gd_parser.h* allows for the instancing of GDParser objects in GDScript by calling `GDParser.new()`. 

*gd_parser.h* was also given a protected method `_bind_methods()` for use in *gd_parser.cpp*, where the following methods are given binds:
```C++
Error parse(p_code, p_base_path, p_just_validate, p_self_path, p_for_completion)
String get_error()
int get_error_line()
int get_error_column()
```