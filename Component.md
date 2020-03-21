## Creation
Creating a component can be quite some work, however, using [this](https://github.com/SGS-Ivar/Lamp/releases/) 
you can download and install an item template for visual studio.
Below I will talk through the different abstract methods:
```cpp
virtual void Initialize() override;
virtual void Update(Lamp::Timestep someTS) override;
virtual void OnEvent(Lamp::Event& someE) override;
virtual void Draw() override;
virtual void SetProperty(Lamp::ComponentProperty& someProp, void* someData) override;
```

### Initialize
The initialize method is called once the component has been created and is ready to be used. It looks like this:
```cpp
virtual void Initialize() override;
```
In the initialize method you can, for example, add new components to the entity, you can set positions and so on.
In conclusion, the initialize method is where the component start and where you should start.

### Update
The update method gets called every frame and is where you should update your component, it looks like this:
```cpp
virtual void Update(Lamp::Timestep ts) override;
```
The update method gives you the variable ```ts``` which is how much time which has elapsed since the last update.
In the update method, you can handle input, handle movement and so on.

### OnEvent

### Draw

### SetProperty