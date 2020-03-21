## Creation
Creating a component can be quite some work, however, using [this](https://github.com/SGS-Ivar/Lamp/releases/) 
you can download and install an item template for visual studio.
Below I will talk through the different abstract methods.

### Initialize
The initialize method is called once the component has been created and is ready to be used. It looks like this:
```cpp
virtual void Initialize() override;
```
In the initialize method you can, for example, add new components to the entity, you can set positions and so on.
In conclusion, the initialize method is where the component start and where you should start.

### Update

### OnEvent

### Draw

### SetProperty