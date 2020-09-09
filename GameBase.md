### What is it?
GameBase is quite simply the base class for the Game class which is the starting point for a game.

## Functionality
The functionality of GameBase is to have a base for games, which is updated in either the "GameLauncher" or the "Sandbox".

## Usage
To use GameBase you need to have a class which derives from GameBase and override the methods ```OnStart``` and ```OnEvent```

### Functions
Where [] is output and () is input.

## Others
* OnStart ```[void]```
  * OnStart is called once everything has been set up and the engine is ready to be used.
* OnEvent ```[void] (Event& e)```
  * OnEvent is called every time there is an event and should be used to hook onto updates and such whithin the game class.