Merging with Unity can be difficult as many of the scene changes are not stored directly within code and are often stored as arbitrary binary or unreadable text files. This means that if there are conflicts within scenes it is almost impossible to decide what changes stay and which go. 

The solution to this issue is Assets. Unity stores assets as their own isolated objects, containing references to attached scripts and other objects. When you make changes within a branch, always save your changes within assets that can then be easily readded to the scene. 

Instead of trying to merge the scenes themselves, I took the path of always keeping the status of the main intact as it was. Meaning that no changes were made to the main scene when it is merged.

After you merge your branch with an unchanged scene, you can then make a hotfix to the main where you take your saved asset and redrag it back into the main scene. Then just commit these changes to the main. 

This is the easiest way to prevent scene conflicts in Unity, simple merge only your saved assets and readd them into the scene after the merge.

The steps that I use for merging when there are conflicts:

1. Make a new branch from the one you want to merge into.
2. Make copies of the scripts and prefab assets that you want to merge into that branch.
3. Go into the newly created branch and move the assets back into that branch and into the scene.
4. Merge the newly created branch back into the branch that you want to merge into.

The purpose of creating a new branch is to allow you to test and make sure the assets are added in properly before impacting the desired branch.