## Git LFS
### Install Git LFS
Installing git LFS is quite simple, and is described on the download page: [Git-LFS](https://git-lfs.com/). To do so, download the package on from the git LFS page, and then use the git lfs install command to install git LFS on your machine.
### Tracking Files
Tracking files tells git that you want to use LFS on these specific files. Whenever you track a file, it is added to a .gitattributes file that must be included in the commit and push in order to function. There are a few ways to track files using git lfs track. 
The first is what git LFS informs us of on their page. This is to track files of specific types using git lfs track "*filetype". For example: git lfs track "*.txt" should track all files with the extension .txt. I had minimal success using this method of tracking. 
The second method is to track specific files using their file path using: git lfs track <filepath>. For example: git lfs track myFolder/file.txt would track file.txt.
The final method is to track an entire folder using: git lfs track foldername/** For example: git lfs track myFolder/** would track all the contents of myFolder.

## gitIgnore

## Uploading
