# Managing Colliders

If there are objects that contain complex shapes, it is best to not use that shape to create the colliders as the mesh collider used would have many vertexes, this should especially be managed if that object can be cloned a lot such as the bottles in this project. 

You can often combine colliders if you want a more complex shape for example if you want a cylinder collider you can use a capsule collider for most of it and then a box collider to give the flat bottoms.