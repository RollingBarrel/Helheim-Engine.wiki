#### Setting Up the Scene
Ensure that your scene includes the following items:
1. **GameManager**
2. **AudioManager** (This GameObject must also have an AudioSource component)
3. **AudioListenerComponent** (Usually follows with Player or Camera)

#### Calling Audio Action
In your script, you can call audio functions as follows:
```cpp
GameManager::GetInstance()->GetAudio()->AUDIOACTION;
```

The available AUDIOACTION functions include:

#### Playing Audio
```cpp
// Play background music (BGM)
// Parameters:
// - BGM: Enum defined in AudioManager.h
// - id: Optional, to authenticate the audio
// - position: Optional, if the audio has 3D information (default: {0.0f, 0.0f, 0.0f})
// Returns: An audio id, to control the audio later (pause, stop, release, etc.)
int Play(BGM bgm, int id = -1, float3 position = {0.0f, 0.0f, 0.0f});

// Play sound effects (SFX)
// Parameters:
// - SFX: Enum defined in AudioManager.h
// - id: Optional, to authenticate the audio
// - position: Optional, if the audio has 3D information (default: {0.0f, 0.0f, 0.0f})
// Returns: An audio id, to control the audio later (pause, stop, release, etc.)
int Play(SFX sfx, int id = -1, float3 position = {0.0f, 0.0f, 0.0f});
```
Example
- `mBGM1ID = GameManager::GetInstance()->GetAudio()->Play(BGM::LEVEL1);`
- `mSFX4sID = GameManager::GetInstance()->GetAudio()->Play(SFX::GUNFIRE, mSFX4sID, mGameObject->GetPosition());`

#### Release Audio
To free memory when the audio is no longer playing
```cpp
// Release background music memory
// Parameters:
// - BGM: Enum defined in AudioManager.h
// - id: Optional, to authenticate the audio memory to release
// Returns: -1 if successfully released
int Release(BGM bgm, int id);

// Release sound effects memory
// Parameters:
// - SFX: Enum defined in AudioManager.h
// - id: Optional, to authenticate the audio memory to release
// Returns: -1 if successfully released
int Release(SFX sfx, int id);
```

Example
- `mSFX4sID = GameManager::GetInstance()->GetAudio()->Release(SFX::GUNFIRE, mSFX4sID);`

#### Playing One-Shot Sound Effects
For one-time sound effects that **do not need** to be released:
```cpp
// Play a one-shot sound effect 
// Parameters:
// - SFX: Enum defined in AudioManager.h
// - position: Optional, if the audio has 3D information (default: {0.0f, 0.0f, 0.0f})
void PlayOneShot(SFX sfx, float3 position = {0.0f, 0.0f, 0.0f});
```
Example
- `GameManager::GetInstance()->GetAudio()->PlayOneShot(SFX::PLAYER_FOOTSTEP, mGameObject->GetPosition());`

#### Pausing and Resuming Audio
```cpp
// Pause or resume background music
// Parameters:
// - BGM: Enum defined in AudioManager.h
// - id: To authenticate the audio memory to pause/resume
// - pause: True to pause, false to resume
void Pause(BGM bgm, int id, bool pause);

// Pause or resume sound effects
// Parameters:
// - SFX: Enum defined in AudioManager.h
// - id: To authenticate the audio memory to pause/resume
// - pause: True to pause, false to resume
void Pause(SFX sfx, int id, bool pause);
```
Examples
- `GameManager::GetInstance()->GetAudio()->Pause(BGM::MAINMENU, mBGM3ID, true);`
- `GameManager::GetInstance()->GetAudio()->Pause(BGM::MAINMENU, mBGM3ID, false);`

#### Updating Audio Parameters
```cpp
// Update background music parameter by name
// Parameters:
// - BGM: Enum defined in AudioManager.h
// - id: To authenticate the audio memory to update
// - name: Parameter name
// - value: Parameter value
void UpdateParameterValueByName(BGM bgm, int id, const char* name, const float value);

// Update sound effects parameter by name
// Parameters:
// - SFX: Enum defined in AudioManager.h
// - id: To authenticate the audio memory to update
// - name: Parameter name
// - value: Parameter value
void UpdateParameterValueByName(SFX sfx, int id, const char* name, const float value);
```
Example
- `GameManager::GetInstance()->GetAudio()->UpdateParameterValueByName(BGM::LEVEL1,mBGM1ID, "Area", 80);`

The name of parameter depends on composer decision, you can open AudioSourceComponent in inspector to find parameters

![image](https://github.com/RollingBarrel/Helheim-Engine/assets/61742408/571c6f49-fcf9-42dd-9f2e-00f4af08d91d)


#### Full example
You can review full example in this [file](https://github.com/RollingBarrel/Helheim-Engine/blob/ea6089fa086edf7d0d7df7d7b8b9ccde5827cf28/Engine/Scripting/AudioTester.cpp), you can also go `testaudio` scene to try features.

#### Where are emuns defined?
[AudioManager.h](https://github.com/RollingBarrel/Helheim-Engine/blob/6bc748ffb6c7ba488683aedcf2cef066eb71e217/Engine/Game/Assets/Scripts/AudioManager.h)