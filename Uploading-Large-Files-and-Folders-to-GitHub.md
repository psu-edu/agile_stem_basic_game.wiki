## Git LFS
It is necessary to use Git LFS for pushing files that are normally too large for repositories such as GitHub. For GitHub, this limit is a file size of 100 mb. 

### Install Git LFS
Installing git LFS is quite simple, and is described on the download page: [Git-LFS](https://git-lfs.com/). To do so, download the package on from the git LFS page, and then use the git lfs install command to install git LFS on your machine.
### Tracking Files

Tracking files tells git that you want to use LFS on these specific files. Whenever you track a file, it is added to a .gitattributes file that must be included in the commit and push in order to function. There are a few ways to track files using git lfs track. 

The first is what git LFS informs us of on their page. This is to track files of specific types using git lfs track "*filetype". For example: git lfs track "*.txt" should track all files with the extension .txt. I had minimal success using this method of tracking. 
The second method is to track specific files using their file path using: git lfs track <filepath>. For example: git lfs track myFolder/file.txt would track file.txt.
The final method is to track an entire folder using: git lfs track foldername/** For example: git lfs track myFolder/** would track all the contents of myFolder.

I had the most success with tracking entire folders at a time. The downside to this, is that it does fill up the 2 GB limit of git LFS quickly.

To then check if the files you want to check are being tracked properly, use git lfs ls-files.

## gitIgnore

Projects, such as Unity Projects often have many files which are unnecessary to be in the repository, as they can be rebuilt on the users' personal machines. Using a gitIgnore file tells git that certain files and folders do not need to be uploaded to a git repository. 

When making a repository, there is the option to choose a gitIgnore file for thetype of project you are working on. This will add gitIgnore file including everything that you can ignore for your project. You may want to manually add more items to ignore as well depending on your project.

Git repositories do not always add gitIgnore files properly for your project, meaning that it may have incorrect pathing for the files you want ignored. I would recommend using an IDE such as Visual Studio Code to see if files are being ignored properly. If you clone a repository in this IDE and look at the files, if the files you wish to ignore are grayed-out, then they are properly being ignored.

## Commit and Push with Previous Methods

You need to ensure that both the .gitattributes and .gitignore files are added to the git commit and git push, otherwise they will not function properly.

As I stated using an IDE can make this process simpler as it can easily clone and connect to a repository, as well as give extra information that can be difficult to view otherwise. 

If you are using the free version of git LFS, the size of all tracked files needs to be under 2 GB. Git LFS can only process 2 GB at a time and if there is more it will throw an error. If you have a large project that you need to track, break up the project into multiple commits. Payed versions of git LFS can process more than 2 GB at a time.
