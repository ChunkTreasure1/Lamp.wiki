## What is it?
An entity in Lamp is what every dynamic object is made of, such as the player or an enemy

### Creation
An empty entity can be created using this code:

```cpp
#include <Lamp/Objects/Entity/Entity.h>
...

Entity* pEntity = Lamp::Entity::Create();
```

This entity will only contain basic transformations: position, rotation, and scale.
To extend the behavior of the entity, [components](https://github.com/SGS-Ivar/Lamp/wiki/Component) must be created.
There are a couple of methods in entity to handle [components](https://github.com/SGS-Ivar/Lamp/wiki/Component).

### Removal
Entities are currently being removed by calling destroy on the entity itself.
To remove an entity use this:
```cpp
pEntity->Destroy();
```
This will remove the entity and remove all of it's [components](https://github.com/SGS-Ivar/Lamp/wiki/Component).

### Component Handling
A component can be added to an entity using:
```cpp
Ref<Component> pComp = m_pEntity->GetOrCreateComponent<Component>();
```
This will create and return the created component. Also if the [component](https://github.com/SGS-Ivar/Lamp/wiki/Component) already exists it will only return it,
as the name implies.

If you simply want to get a component use:
```cpp
Ref<Component> pComp = m_pEntity->GetComponent<Component>();
```
This will return the [component](https://github.com/SGS-Ivar/Lamp/wiki/Component) if it exists, otherwise, it will return nullptr.

You can use both of these like this:
```cpp
if(Ref<Component> pComp = m_pEntity->GetComponent<Component>())
{
    //Use pComp
}
```
This way you check if the returned [component](https://github.com/SGS-Ivar/Lamp/wiki/Component) is nullptr or not.

To remove a component you use:
```cpp
bool removed = m_pEntity->RemoveComponent(ComponentPtr);
```
Where ComponentPtr is the actual component object.

You can also use:
```cpp
bool removed = m_pEntity->RemoveComponent<Component>();
```

## Functions
Where [] is output and () is input.

### Getters
* GetComponents ```[std::vector<Ref<EntityComponent>>]```
  * Returns an std::vector of all the components the entity currently has.
* GetPosition ```[const glm::vec3&]```
  * Returns a glm::vec3 of the entity's current position.
* GetRotation ```[const glm::vec3&]```
  * Returns a glm::vec3 of the entity's current rotation.
* GetScale ```[const glm::vec3&]```
  * Returns a glm::vec3 of the entity's current scale.
* GetName ```[const std::string&]```
  * Returns the name of the entity.
* GetModelMatrix ```[glm::mat4&]```
  * Returns the entity's current model matrix.
* GetPhysicalEntity ```[Ref<PhysicalEntity>&]```
  * Returns the physical entity which is associated with this entity

### Setters
* SetPosition ```[void] (const glm::vec3&)```
  * Sets the entity's position.
* SetRotation ```[void] (const glm::vec3&)```
  * Sets the entity's rotation.
* SetScale ```[void] (const glm::vec3&)```
  * Sets the entity's scale.
* SetName ```[void] (const std::string&)```
  * Sets the entity's name.
* SetModelMatrix ```[void] (const glm::mat4&)```
  * Sets the entity's model matrix.