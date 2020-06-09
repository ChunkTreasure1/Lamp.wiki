## What is it?
An entity in Lamp is what every dynamic object is made of, such as the player or an enemy

### Creation
An empty entity can be created using this code:

```cpp
#include <Lamp/Level/LevelSystem.h>
...

IEntity* pEnt = Lamp::EntityManager::Get->Create();
```

This entity will only contain basic transformations: position, rotation, and scale.
To extend the behavior of the entity, [components](https://github.com/SGS-Ivar/Lamp/wiki/Component) must be created.
There are a couple of methods in entity to handle [components](https://github.com/SGS-Ivar/Lamp/wiki/Component).

### Removal
Entities are currently being removed by getting the current EntityManager.
To remove an entity use this:
```cpp
bool removed = Lamp::EntityManager::Get->Remove(pEntity);
```
This will remove the entity and remove all of it's [components](https://github.com/SGS-Ivar/Lamp/wiki/Component).

### Component Handling
A component can be added to an entity using:
```cpp
Ref<Component> pComp = m_pEntity->GetOrCreateComponent<Component>();
```
This will create and return created component. Also if the [component](https://github.com/SGS-Ivar/Lamp/wiki/Component) already exists it will only return it,
as the name implies.

If you simply want to get a component use:
```cpp
Ref<Component> pComp = m_pEntity->GetComponent<Component>();
```
This will return the [component](https://github.com/SGS-Ivar/Lamp/wiki/Component) if it exists, otherwise it will return nullptr.

You can use both of these like this:
```cpp
if(Ref<Component> pComp = m_pEntity->GetComponent<Component>())
{
    //Use pComp
}
```
This way you check if the returned [component](https://github.com/SGS-Ivar/Lamp/wiki/Component) is nullptr or not.

## Functions
Where [] is output and () is input.

### Getters
* GetComponents ```[std::vector<Ref<EntityComponent>>]``` 
* GetPosition ```[const glm::vec3&]```
* GetRotation ```[const glm::vec3&]```
* GetScale ```[const glm::vec3&]```
* GetName ```[const std::string&]```
* GetModelMatrix ```[glm::mat4&]```
* GetPhysicalEntity ```[Ref<PhysicalEntity>&]```

### Setters
* SetPosition ```[void] (const glm::vec3&)```
* SetRotation ```[void] (const glm::vec3&)```
* SetScale ```[void] (const glm::vec3&)```
* SetName ```[void] (const std::string&)```
* SetModelMatrix ```[void] (const glm::mat4&)```