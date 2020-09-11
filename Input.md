## What is it?
The Input class is a pure virtual class with static methods that gets overridden based on which platform it's supposed to be used for.

### Functionality
The functionality of the Input class is quite simple, it is used to check whether or not an input has been pressed, released, or whatnot.

### Usage
To use the input class you must include this: ```#include <Lamp/Input/Input.h>``` you can then use it like this: ```Lamp::Input::Method()``` where "Method()" is the method you want to use. 

## Functions
Where [] is output and () is input

### Getters
* GetMouseX ```[float]```
 * Returns the current X position of the mouse with the top-left corner being (0, 0).
* GetMouseY ```[float]```
 * Returns the current Y position of the mouse with the top-left corner being (0, 0).
* GetMousePosition ```[std::pair<float, float>]```
 * Returns a pair of floats which give the X and Y position of the mouse, with (0, 0) being in the top-left corner.

### Others
* IsKeyPressed ```[bool] (int keyCode)```
 * Returns whether a certain key is pressed or not.
* IsKeyReleased ```[bool] (int keyCode)```
 * Returns whether a certain key is released or not.
* IsMouseButtonPressed ```[bool] (int button)```
 * Returns whether a certain mouse button is pressed or not.
* IsMouseButtonReleased ```[bool] (int button)```
 * Returns whether a certain mouse button is released or not.