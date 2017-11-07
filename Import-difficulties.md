## Intro
Throughout the project we had multiple problems regarding import into godot. Most were our own lack of knowledge, but can also be blamed on poor gui development and nonworking import alternatives. Below you will see a detailed overview of the individual problems.


### Scene import from blender
The first week we struggled with getting 3d object into godot from blender. Ether we got the object and collision shape but not the textures, or the the collision shape was missing but the textures worked. In most other similar situations the phrase "Google it" would be enacted, and a solution found. But in this case ether the problem was "too easy" to be explained or just plane out missing from the basic godot docs. Here it's important to mention that the problem was made difficult not by godot alone but also blenders faulty exporting technics. The problem was finally solved by using the Collada exporter in blender and the scene import option in godot. Still after all this trial and error the godot auto reimport fails sometimes. This auto reimport seems to happen once godot senses a change in the .dea-file (the Collada exporting product) and not when it's finished changing. So the working theory is that godot import a non finished .dea-file. The result is an object with only some of the textures working, or the repetitive texture option being missing even once the entire collision shape was non existing. 

### Direct texture import 
