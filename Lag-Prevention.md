# Managing Colliders

If there are objects that contain complex shapes, it is best to not use that shape to create the colliders as the mesh collider used would have many vertexes, this should especially be managed if that object can be cloned a lot such as the bottles in this project. 

You can often combine colliders if you want a more complex shape for example if you want a cylinder collider you can use a capsule collider for most of it and then a box collider to give the flat bottoms.

# Optimizing Meshes

Some meshes are super complex and create multiple vertices/triangles that will eventually lag the game when the object is spawned frequently. If possible, the mesh should be reduced in its quality in order to prevent lag.

Free Unity Optimizer : https://assetstore.unity.com/packages/tools/modeling/mesh-optimizer-154517 
The unity add-on gives the user a script to run for optimizing meshes. This script is called "Optimize Mesh". Add the script to the item being optimized and choose the quality of the item. 

0 means less quality.
1 means more quality.
Preferably the mesh quality should be as low as possible without affecting the general shape and view of the object. Once the user clicks the button from the script component to optimize, they must save the mesh using Save Mesh button. 