## What is it?
The window class is a base class for windows, based on different renderers.

### Functionality
The window class is a virtual class containing different virtual methods for the window. 

### Usage
To create a window you use ```Window::Create(WindowProps)``` which returns a ```Scope<Window>```. The WindowProps is a struct defined in the same header as Window and has the properties: ```std::string Title```, ```uint32_t Width```, ```uint32_t Height``` and ```bool IsVSync``` which simply tells the window constructor how the window should look. 

## Functions
Where [] is output and () is input.

### Getters
* GetWidth const ```[uint32_t]```
  * Returns the width of the application window.
* GetHeight const ```[uint32_t]```
  * Returns the height of the application window.
* GetIsVSync const ```[bool]```
  * Returns whether VSync is on or off.
* GetNativeWindow const ```[void*]```
  * Returns the memory address of the "native window" which could be for example a GLFWwindow pointer 

### Setters
* SetEventCallback ```[void] (const EventCallbackFn&)```
  * Sets the function which should be called upon an event, where "EventCallbackFn" is: ```std::function<void(Event&)>;```
* SetIsVSync ```[void] (bool)```
  * Sets whether the window should use VSync or not.

### Other
* Update ```[void] (Timestep)```
  * Updates the window.
* ShowCursor ```[void] (bool)```
  * Sets whether the cursor should be hidden or not.
