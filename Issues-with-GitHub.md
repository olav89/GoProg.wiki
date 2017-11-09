# Scene External Resources
A problem with Godot is the way ID's are handled in scenes. Adding a resource will reorder the resources, and they do not retain their previous ID. Hence, when several people work on the same scenes a manual merge must be done.

For one merge, these were all the current ID's:
```
 -[ext_resource path="res://assets/menu/helpmenu.tscn" type="PackedScene" id=5]
 -[ext_resource path="res://assets/sound/typing.smp" type="Sample" id=6]
 -[ext_resource path="res://assets/sound/walking.smp" type="Sample" id=7]
 -[ext_resource path="res://assets/menu/settingsmenu.tscn" type="PackedScene" id=8]
```
These were all rewritten after adding a resource:
```
 +[ext_resource path="res://assets/sound/typing.smp" type="Sample" id=5]
 +[ext_resource path="res://assets/sound/walking.smp" type="Sample" id=6]
 +[ext_resource path="res://assets/art/texture/journal/journal-bg.tex" type="Texture" id=7]
 +[ext_resource path="res://assets/menu/helpmenu.tscn" type="PackedScene" id=8]
 +[ext_resource path="res://assets/menu/settingsmenu.tscn" type="PackedScene" id=9]
```

This handling of id's makes merging messy at times (the id's are all used 1 or more places), and there is discussion in the community about changes to this system. See [this](https://github.com/godotengine/godot/issues/6527) issue.