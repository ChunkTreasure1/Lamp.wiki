## What is it?
The FileSystem class is a class that only contains static methods which are mostly helper functions for getting file paths and such.

### Functionality
FileSystem has a lot of functionality, it has the ability to get the folders in the asset folder, get all files in a folder, get a file from a dialogue and more.

### Usage
To use FileSystem you need to include ```#inlude <Lamp/Input/FileSystem.h>``` and to access the methods you do ```Lamp::FileSystem::MethodHere()``` where "MethodHere()" is the method you want.

## Functions
Where [] is output and () is input.

## Getters
* GetAssetFolders ```[std::vector<std::string>]```
 * Returns an std::vector containing the names of all folders in the "assets" folder.
* GetFiles ```[std::vector<std::string>] (std::string& path)```
 * Returns an std::vector containing the name of all files in a certain folder.
* GetLevelFiles ```[std::vector<std::string>] (std::string& path)```
 * Returns an std::vector containing the name of all .level files in a certain folder.
* GetFolders ```[std::vector<std::string>] (std::string& path)```
 * Returns an std::vector containing all the folders in a certain folder.
* GetFileFromDialogue ```[std::string]```
 * Returns the filepath of a file chosen in the opened file dialogue.

## Others
* ContainsFolder ```[bool] (std::string& path)```
 * Returns whether a folder contains a folder or not
* PrintFoldersAndFiles ```[void] (std::vector<std::string>>& files, int startId = -1)```
 * A recursive function which "prints" all the folders and files in ImGui.
* PrintLevelFiles ```[void] (std::vector<std::string>& files, int startId = -1)```
 * A recursive function which "prints" all the .level files in ImGui.