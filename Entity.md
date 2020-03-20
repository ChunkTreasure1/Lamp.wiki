# Entity

## What is it?
An entity in Lamp is what every dynamic object is made of, such as the player or an enemy

#### Creation
An empty can be created using this code:

```cpp
#include <Lamp/Level/LevelSystem.h>
...

IEntity* pEnt = Lamp::LevelSystem::GetCurrentLevel()->GetEntityManager().Create();
```

