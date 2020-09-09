## What is it?
The application class is a singleton class that handles most of the engine functionality.

### Functionality
Application is the main class of the engine, it handles the creation of the actual window to initializing the renderer and running the main loop. The application class also sends all the events as it's the first one to get it. 

### Usage
The application class is used to create a new actual application. What you do is that you derive another class, for example, "Sandbox", and override the virtual methods, thru these virtual methods you then run the game code and such.

## Functions
Where [] is output and () is input.

### Getters
* Get ```[Application&]```
  * Returns the application instance as a reference.
* GetWindow ```[Window&]```
  * Returns the window instance as a reference.
* GetFrameTime ```[const FrameTime&]```
  * Returns the current frame time of the application.

### Others
* PushLayer ```[void] (Layer* pLayer)```
 * Adds an application layer to the applications layer stack.
* PushOverlay ```[void] (Layer* pLayer)```
 * Adds an application layer as an overlay to the other layers.