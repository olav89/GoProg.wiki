# Why do a custom build?
The motivation for making a custom build of Godot was to gain access to the GDScript parser to use it for ingame code-validation. Godot can be compiled with [custom modules](http://docs.godotengine.org/en/stable/development/cpp/custom_modules_in_cpp.html) (or changes to the source code) written in C++. GDScript is a module in the engine, and to bind methods to GDScript a custom build was necessary.

# Compiling
Our custom version of Godot (based from 2.1.4-stable) can be found [**here**](https://github.com/olav89/godot/tree/bind-parser). Download the branch **bind-parser** or clone the repository with git.

**_IMPORTANT: Make sure you are on the branch bind-parser or the wrong version will be compiled._**

Read and follow the documentation for compiling: 
* [X11](http://docs.godotengine.org/en/stable/development/compiling/compiling_for_x11.html) 
* [Windows](http://docs.godotengine.org/en/stable/development/compiling/compiling_for_windows.html)

Note: scons has a recent update that means lots of python code gives errors (print requires parentheses) so you might have to roll back to an earlier version of scons (2.4.1)

To compile, navigate to the *godot* folder in the cloned/downloaded repository and follow the steps in the documentation. After compiling there will be an executable version of Godot in the *bin* folder.

# Export Templates
Documentation for compiling export templates can be found [here for X11](http://docs.godotengine.org/en/stable/development/compiling/compiling_for_x11.html#building-export-templates) and [here for Windows](http://docs.godotengine.org/en/stable/development/compiling/compiling_for_windows.html#creating-windows-export-templates)

The templates will be created in the *bin* folder and can be used as custom release export templates in the editor.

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