# Scene External Resources
A problem with Godot is the way ID's are handled in scenes. Every time a resource is added or deleted all resources are reordered alphabetically, hence not retaining their previous ID's. If several people are working with resources in scenes a manual merge is needed.

As an example, these were all the ID's on the master branch scene before a new commit:
```
 -[ext_resource path="res://assets/menu/helpmenu.tscn" type="PackedScene" id=5]
 -[ext_resource path="res://assets/sound/typing.smp" type="Sample" id=6]
 -[ext_resource path="res://assets/sound/walking.smp" type="Sample" id=7]
 -[ext_resource path="res://assets/menu/settingsmenu.tscn" type="PackedScene" id=8]
```
These were all rewritten after adding a resource to the scene:
```
 +[ext_resource path="res://assets/sound/typing.smp" type="Sample" id=5]
 +[ext_resource path="res://assets/sound/walking.smp" type="Sample" id=6]
 +[ext_resource path="res://assets/art/texture/journal/journal-bg.tex" type="Texture" id=7]
 +[ext_resource path="res://assets/menu/helpmenu.tscn" type="PackedScene" id=8]
 +[ext_resource path="res://assets/menu/settingsmenu.tscn" type="PackedScene" id=9]
```

This handling of ID's makes merging messy at times (the id's are all used 1 or more places), and there is discussion in the community about changes to this system to make Godot more VCS-friendly. [Issue on their GitHub](https://github.com/godotengine/godot/issues/6527)