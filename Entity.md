## What is it?
An entity in Lamp is what every dynamic object is made of, such as the player or an enemy

### Creation
An empty entity can be created using this code:

```cpp
#include <Lamp/Level/LevelSystem.h>
...

IEntity* pEnt = Lamp::LevelSystem::GetCurrentLevel()->GetEntityManager().Create();
```

This entity will only contain basic transformations: position, rotation, and scale.
To extend the behavior of the entity, [components](https://github.com/SGS-Ivar/Lamp/wiki/Component) must be created.
There are a couple of methods in entity to handle [components](https://github.com/SGS-Ivar/Lamp/wiki/Component).

### Removal
Entities are currently being removed by getting the current EntityManager.
To remove an entity use this:
```cpp
bool worked = Lamp::LevelSystem::GetCurrentLevel()->GetEntityManager().Remove(pEntity);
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