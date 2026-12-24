---
name: game-audio-middleware
description: Integrates Audiokinetic Wwise or FMOD Studio into Unity, Unreal Engine or Godot games, covering installing the integration, loading banks or SoundBanks, posting events from code, driving parameters, RTPCs, switches and states, 3D listeners and emitters, and mixing with buses, VCAs, snapshots and ducking. Use when a user asks to add FMOD or Wwise, play an FMOD event or post a Wwise event, set a parameter or RTPC, fix missing sounds or bank loading errors, set up 3D audio, or plan an audio mix in a game engine.
---

# Game Audio Middleware (Wwise and FMOD)

Connects an audio middleware project to the game engine so sound designers author sounds and the game triggers them through events and parameters.

## When to use

- Adding FMOD Studio or Wwise to a Unity, Unreal or Godot project.
- Writing the game-side code: events, parameters, listeners, bank loading.
- Debugging silent events, wrong 3D positions or bank errors.
- Planning the mix structure (buses, ducking, snapshots or states).

## When not to use

- Simple games that only need the engine's built-in audio.
- Licensing questions: both vendors have license terms and budget tiers. Point the user to the Audiokinetic and FMOD licensing pages; do not state terms or costs.

## Before you start

Confirm:

1. Middleware and exact version, and engine and exact version. Integration packages are built for specific engine and middleware versions; check the vendor's compatibility table.
2. Target platforms (each needs its own built banks).
3. Who owns the sound project, and where built banks are written.
4. Engine support: Unity and Unreal have official integrations from both vendors. Godot support for both is through community-maintained plugins; check the plugin's repository for the supported Godot version.

## Workflow

### 1. Install the integration

- FMOD + Unity: import the FMOD for Unity package, then set the Studio project path or build folder in FMOD > Edit Settings.
- FMOD + Unreal: copy the FMODStudio plugin into the project's `Plugins` folder; set the bank output directory in Project Settings > FMOD Studio.
- Wwise + Unity or Unreal: install through the Audiokinetic Launcher ("Integrate Wwise into project").
- Godot: install the community plugin that matches the Godot version and follow its README.

### 2. Banks

- FMOD: build banks in FMOD Studio (File > Build). The Master bank and its strings bank must load first. Load others with a Studio Bank Loader component or `RuntimeManager.LoadBank`.
- Wwise: generate SoundBanks in the Wwise Authoring tool. Recent Wwise versions can auto-define SoundBanks; older setups need bank definitions. In Unity use an `AkBank` component or `AkBankManager`; in Unreal, banks or auto-loaded assets depend on the integration version.
- Rebuild banks for every platform after any sound change, and check them into the location the engine reads.

### 3. Trigger events (Unity examples)

FMOD:

```csharp
using FMODUnity;
public EventReference footstep;            // assign in Inspector
RuntimeManager.PlayOneShot(footstep, transform.position);

FMOD.Studio.EventInstance engine = RuntimeManager.CreateInstance(engineRef);
RuntimeManager.AttachInstanceToGameObject(engine, gameObject);
engine.start();
engine.setParameterByName("RPM", rpm);
// when done:
engine.stop(FMOD.Studio.STOP_MODE.ALLOWFADEOUT);
engine.release();
```

Wwise:

```csharp
AkSoundEngine.PostEvent("Play_Footstep", gameObject);
AkSoundEngine.SetRTPCValue("RPM", rpm, gameObject);
AkSoundEngine.SetSwitch("Surface", "Gravel", gameObject);
AkSoundEngine.SetState("GameState", "Combat");
```

Recent Wwise Unity integrations renamed the `AkSoundEngine` class; check the integration's API reference for the installed version. In Unreal, use the integration's Blueprint nodes (Post Event, Set RTPC Value, Play Event at Location) or their C++ equivalents.

### 4. 3D audio

- One listener, usually on the camera or player: FMOD `StudioListener`, Wwise `AkAudioListener` (Unity).
- Emitters must follow the object: attach instances (FMOD) or post on the moving game object (Wwise `AkGameObj`).
- Set attenuation and spatialization in the sound project, not in code.

### 5. Mixing

- Group sounds into buses: Music, SFX, UI, Dialogue, Ambience.
- FMOD: VCAs for player volume sliders (`RuntimeManager.GetVCA("vca:/Music").setVolume(v)`); snapshots for states like pause or underwater; sidechain for ducking.
- Wwise: game-facing volume via RTPCs on buses; States for global mix changes; auto-ducking on buses or meter-driven sidechain.
- Set a loudness target with the team and check with the middleware's loudness meters.

### 6. Profile

Connect FMOD Studio's Live Update or the Wwise Profiler to the running game to see events, voices, CPU and memory.

## Checks

- Every event name or reference in code exists in the built banks (no typos, no unbuilt events).
- Every created instance is released; looping sounds are stopped on object destroy and scene change.
- Banks load before first use and unload when no longer needed.
- Voice limits and virtual voice settings keep CPU in budget on the lowest target platform.
- The profiler shows no errors for missing banks or events during a playthrough.

## Common mistakes

- Banks built for one platform only.
- String event paths that break when the sound designer renames an event; prefer references or GUIDs where the integration supports them.
- Instances created every frame and never released.
- Setting volume in code instead of in the mix.

## Output

- Integration steps done, code added (by file), and the bank build and load setup.
- A list of event and parameter names the game uses, for the sound designer.
- Any version or platform issues found.
