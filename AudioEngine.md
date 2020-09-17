## What is it?
The AudioEngine is a singleton that handles all audio in the engine.

### Functionality
The AudioEngine has the ability to load banks from FMOD and play 3D and 2D events. It is also able to play single audio files. 

### Usage
To be able to use the AudioEngine you need to include: ```#include <Lamp/Audio/AudioEngine.h>```, then you can use it: ```Lamp::AudioEngine::Method()```, where method is the method you would like to use.

## Functions
Where [] is output and () is input.

## Getters
* Get ```[Ref<AudioEngine>&]```
  * Returns the static instance of the audio engine.
* GetEventParameter ```[void] (const std::string& name, const std::string& paramName, float* parameter)```
  * Sets the given ```float*``` to the current value of the parameter.

## Setters
* SetEventParameter ```[void] (const std::string& name, const std::string& paramName, float value)```
  * Sets the event parameter to the provided value.
* SetChannel3DPosition ```[void] (int channel, const glm::vec3& position)```
  * Sets the position of a specific audio channel.
* SetChannelVolume ```[void] (int channel, float value)```
  * Sets the volume of a specific audio channel.
* SetListenerAttributes ```[void] (const Listener& listener, const ListenerAttributes& attr)```
  * Sets the position, velocity, forward vector and up vector of the specified listener.

## Others
* LoadBank ```[void] (const std::string& name, FMOD_STUDIO_LOAD_BANK_FLAGS flags)```
  * Loads an FMOD bank of the specified name and flags.
* LoadEvent ```[void] (const std::string& name)```
  * Loads an event from FMOD of the specified name.
* LoadSound ```[void] (const std::string& name, bool threeD = false, bool looping = false, bool stream = false)```
  * Loads a sound of the specified name and settings.
* UnloadSound ```[void] (const std::string& name)```
  * Unloads a sound of the specified name.
* PlaySound ```[int] (const std::string& name, const glm::vec3& pos = { 0.f, 0.f, 0.f }, float volume 1.f)```
  * Plays a sound of a certain name at a certain position and volume and returns the channelId.
* PlayEvent ```[void] (const std::string& name, const glm::vec3& pos)```
  * Plays the specified event at the specified position.
* StopChannel ```[void] (int channel)```
  * Stops playing the specified channel.
* StopEvent ```[void] (const std::string& name, bool immediate = false)```
  * Stops playing the specified event, ```bool immediate``` sets whether it should be stopped immediately or not.
* StopAllChannels ```[void]```
  * Stops all the currently playing channels.
* AddListener ```[Listener]```
  * Adds a listener to the audio engine.
* RemoveListener ```[void] (const Listener& listener)```
  * Removes a listener from the audio engine.
* IsPlaying ```[bool] (int channel) const```
  * Returns whether a channel is playing or not.
* IsEventPlaying ```[bool] (const std::string& name) const```
  * Returns whether the specified event is playing or not.
* DBToVolume ```[float] (float db)```
  * Converts from decibel to linear volume.
* VolumeToDB ```[float] (float volume)```
  * Converts from linear volume to decibel.