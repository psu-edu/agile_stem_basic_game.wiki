# Starting Blender
Blender Guru's tutorial for beginners in blender provides a solid foundation on starting Blender projects. 

https://www.youtube.com/watch?v=B0J27sf9N1Y&list=PLjEaoINr3zgEPv5y--4MKpciLaoQYZB1Z

At the very least, watch from the beginning to the fourth video in the playlist, as the rest are more in depth preparations not relating to making assets for Unity

# Models and Materials

## Blender Kit
Blender Kit (https://www.blenderkit.com) has a variety of different models and materials that can be imported into the Blender project. 
In order to use it, users must first create an account and download Blender Kit located on their site.
Once downloaded, enter blender and find "preferences" in Edit on top left of the screen. Choose the Add-ons section and select Install in the top right of the menu. Choose the zip that was downloaded from Blender Kit. 

Once the Blender Kit is installed, browse Blender and get links from the items. You must manually copy the link given, as the copy link button does not work well. Go back into Blender and go to Object Mode (pressing tab switches between Edit Mode and Object Mode). Around the top middle of the screen will be the Blender Kit extension where you will paste the copied link. Press enter after pasting and press the visibility icon to see the results of the item link. 


https://github.com/psu-edu/agile_stem_basic_game/assets/116741900/0eceb0a1-7722-47ec-b826-2f8a8682ef4e


Note: Some materials from the site do not produce any results, you must then find a different object. 

## TurboSquid
TurboSquid (https://www.turbosquid.com) also offers a variety of 3D assets, however most would require money in order to get the asset.

# Exporting Blender Projects To Unity

Unity allows the assets to be with the usual .blend extension. However, textures and materials used in Blender might not reflect what they look like in Unity if done with .blend.

There are two methods of exporting so the textures and materials look more similar from its original blend file.

## Baking

Some models require baking in order to keep its texture and colors together when it gets transported as a fbx model. 

--Under development--

## FBX exporting

Head to File on the top left of the Screen and hover over the "External Data" section. Press pack resources. Before the next step, make sure the textures (if it exists) folder in your blender project file path is empty. If not, duplicate the textures folder and change the name. (The duplicated texture folder is needed when repacking previous projects, rename it back to textures when running into that problem.) 

Delete the contents of the original texture folder.
Next we want to unpack resources following the same steps. and choose the first option that appears after unpacking. This creates a texture file (if none existed) and moves all the materials and textures into that folder. Rename that folder into the "project_name_materials" in which is then copied into Github Blender Assets folder.

Export the Blender project as .FBX in Export section of File. Move the .FBX file into Blender Assets in Unity. Click on the prefab and locate the "Extract Materials" part of the prefab. Once clicked, we will select the "project_name_materials" for Unity to find the materials and textures it needs for the .FBX file.