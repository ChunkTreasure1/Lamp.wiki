## Creation
Creating a component can be quite some work, however, using [this](https://github.com/SGS-Ivar/Lamp/releases/) 
you can download and install an item template for visual studio.
Below I will talk through the different abstract methods:
```cpp
virtual void Initialize() override;
virtual void OnEvent(Lamp::Event& e) override;
```

### Initialize
The initialize method is called once the component has been created and is ready to be used. It looks like this:
```cpp
virtual void Initialize() override;
```
In the initialize method you can, for example, add new components to the entity, you can set positions and so on.
In conclusion, the initialize method is where the component start and where you should start.

In initialize, you should also define which variables are exposed to the editor, and also be saved.
This is being done like this:
```cpp
SetComponentProperties
({
	{ PropertyType::String, "Path", static_cast<void*>(&m_Path) },
	{ PropertyType::Color, "Texture Tint", static_cast<void*>(&m_TextureTint) }
});
```
This:
```cpp
{ PropertyType::Type, "Name", static_cast<void*>(&m_Data) },
```
Should be used to define a variable, where they are: the type of data, the name of the data and the data itself respectivly. More about component properties [here](https://github.com/SGS-Ivar/Lamp/wiki/Component-properties) 

### OnEvent
The event method can be used for a lot of things, checking input, collisions, application changes and so on. It looks like this:
```cpp
virtual void OnEvent(Lamp::Event& e) override;
```
OnEvent gives you a general event which is later dispatched to other methods, more about events [here](https://github.com/SGS-Ivar/Lamp/wiki/Events/).

## Functions
Where [] is output and () is input

### Getters
* GetOwner ```[Entity*]```
  * Returns the entity which owns the component.
* GetComponentProperties ```[ComponentProperties&]```
  * Returns the components properties making them available to edit.
* GetName ```[const std::string&]```
  * Returns the name of the component.

### Setters
* SetComponentProperties ```(const ComponentProperties&)```
  * Sets the components properties to the provided ones.