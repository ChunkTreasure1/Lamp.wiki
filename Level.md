## What is it?
The level class is what makes up a "scene" or "level" and contains the information of all the objects in that "level".

### Functionality
The functionality of the level class is to be a container of all the objects in a certain level.

### Usage
A Level is created/opened/removed by using the LevelSystem. From the level class, you can get the current BrushManager, EntityManager, and ObjectLayerManager. However, you can get these by simply calling get on them respectively.

## Functions
Where [] is output and () is input.

### Getters
* GetBrushManager ```[Ref<BrushManager>&]```
 * Returns this levels BrushManager.
* GetEntityManager ```[Ref<EntityManager>&]```
 * Returns this levels EntityManager.
* GetObjectLayerManager ```[Ref<ObjectLayerManager>&]```
 * Returns this levels ObjectLayerManager.
* GetName ```[const std::string&]```
 * Returns the name of this level.