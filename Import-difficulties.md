
# Intro
Throughout the project we had multiple issues regarding the import of meshes. Most were our own lack of knowledge, but can also be blamed on poor non-intuitive gui development and not working import alternatives. Below you will see a detailed overview of the individual issues.

## Scene import from blender
The first week we struggled with getting 3d object into godot from blender. Ether we got the object and collision shape but not the textures, or the the collision shape was missing but the textures worked. In most other similar situations the phrase "Google it" would be enacted, and a solution found. But in this case ether the issue was "too easy" to be explained or just plane out missing from the basic godot docs. Here it's important to mention that the issue was made difficult not by godot alone but also blenders Collada exporter. The collada mainstream Collada does not follow the Libre standard for “.dae” files, and therby all scenese importet in godot from blender were broken. The issue was finally solved by using a custom blender addon named “Better Collada exporter” in blender and the scene import option in godot. Still after all this the godot auto scene reimport fails sometimes. This auto reimport seems to happen once godot senses a change in the .dea-file. A hack to this  issue is to delete and reimport the entire scene into godot using the import scene function in godot. This is clearly not a great solution and adds to the list off annoying small but time consuming extra steps. 

The “Better” Collada exporter: https://github.com/godotengine/collada-exporter

## Direct texture import
The Direct import of textures shares much off the same issues as the scene import. It is not a reliable. Especially for the repeating textures with great resolution. One can except that there exists image resolution limit, but not giving a clear message on import failure seams wrong.


![](https://raw.githubusercontent.com/olav89/GoProg/master/doc/Texture%20import%20problem.PNG)
