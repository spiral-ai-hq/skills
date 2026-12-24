---
name: godot-steam
description: Adds Steamworks features to a Godot game using GodotSteam, including installing the GDExtension or precompiled module, initializing the Steam API with an app ID, running callbacks, setting achievements and stats, Steam Cloud saves through Auto-Cloud or the Remote Storage API, exporting builds that ship the Steam API library, and uploading depots with SteamPipe and steamcmd. Use when a user asks to put a Godot game on Steam, use GodotSteam, add Steam achievements or stats, set up cloud saves, fix Steam failing to initialize, or upload a build with steamcmd, app build VDF files or SteamPipe.
---

# Godot + Steam with GodotSteam

Wires Steam achievements, stats and cloud saves into a Godot game, and ships builds through SteamPipe.

## When to use

- A Godot game that will release on Steam.
- Adding or debugging achievements, stats or cloud saves.
- Setting up build uploads with steamcmd.

## When not to use

- Store page, pricing and release settings; those are set in the Steamworks partner site by the developer.
- Multiplayer networking beyond basic lobbies; that needs its own design.

## Before you start

- Ask for the Godot version (3.x or 4.x) and whether the project uses GDScript or C#.
- Ask for the Steam App ID and access to the Steamworks partner site, or test with App ID 480 (Valve's Spacewar sample) until the real ID is ready.
- GodotSteam comes in different forms: a GDExtension (Godot 4, from the Asset Library), a precompiled editor and templates with Steam built in as a module, and a separate server build. The API differs a little between GodotSteam versions and Steamworks SDK versions. Read the GodotSteam documentation (godotsteam.com) for the exact version used, and the Steamworks documentation on partner.steamgames.com.
- Steam must be running and logged in on the test machine.
- Never commit Steam account passwords or steamcmd credentials to the repo.

## Workflow

### 1. Install

- GDExtension: install GodotSteam from the Asset Library or the release zip into `addons/`, restart the editor.
- Module build: use GodotSteam's precompiled editor and its matching export templates.

### 2. Initialize in an autoload

Create `steam_manager.gd` and add it as an autoload:

```gdscript
extends Node

const APP_ID := 480  # replace with the real App ID

func _init() -> void:
    OS.set_environment("SteamAppId", str(APP_ID))
    OS.set_environment("SteamGameId", str(APP_ID))

func _ready() -> void:
    var result: Dictionary = Steam.steamInitEx()
    print("Steam init: ", result)
    if result["status"] != Steam.STEAM_API_INIT_RESULT_OK:
        push_warning("Steam not available: %s" % result["verbal"])

func _process(_delta: float) -> void:
    Steam.run_callbacks()
```

Older GodotSteam versions use `Steam.steamInit()` and different result keys; check the version's docs. Some versions can run callbacks automatically through a project setting instead of `_process`.

### 3. Achievements and stats

1. Define achievements and stats (API names, types) in Steamworks > Stats & Achievements, then publish the changes there.
2. In code:

```gdscript
func grant_achievement(api_name: String) -> void:
    Steam.setAchievement(api_name)
    Steam.storeStats()

func add_kill() -> void:
    var kills: int = Steam.getStatInt("total_kills")
    Steam.setStatInt("total_kills", kills + 1)
    Steam.storeStats()
```

- Older Steamworks SDKs required `Steam.requestCurrentStats()` and waiting for its callback before reading stats; newer SDKs load them at startup. Follow the docs for the installed version.
- Call `storeStats()` at sensible points (level end, achievement earned), not every frame.
- Reset during testing with `Steam.resetAllStats(true)`; never ship that call.

### 4. Cloud saves

Two options:

- Steam Auto-Cloud (no code): in Steamworks, set the save path roots (for example the `user://` folder location per OS) and file patterns. Godot's `user://` maps to an OS-specific folder; check the Godot docs ("Data paths") for where it lands.
- Remote Storage API: `Steam.fileWrite("save1.json", data.to_utf8_buffer())`, `Steam.fileExists("save1.json")`, `Steam.fileRead("save1.json", Steam.getFileSize("save1.json"))`. Set a byte quota and file count in Steamworks.

Handle conflicts (two machines) by keeping a timestamp in the save.

### 5. Export

- Use export templates that match the GodotSteam build (module) or include the GDExtension in the export.
- The Steam API library (`steam_api64.dll`, `libsteam_api.so` or `libsteam_api.dylib`) must ship next to the executable or as the extension's docs say.
- `steam_appid.txt` is for development only; do not ship it in the depot.

### 6. Upload with SteamPipe

1. Download the Steamworks SDK; use `tools/ContentBuilder`.
2. Write an app build script, for example `scripts/app_build_<appid>.vdf`, that points to `ContentRoot` and one depot build script per depot (one depot per OS is common). Copy the formats from the SDK's sample scripts.
3. Run:

```bash
steamcmd +login <builder_account> +run_app_build /abs/path/scripts/app_build_<appid>.vdf +quit
```

4. In Steamworks > SteamPipe > Builds, set the build live on a beta branch first, test, then promote to the default branch.

Use a dedicated build account with only the permissions it needs. Steam Guard will prompt on first login.

## Checks

- Running from the editor with Steam open prints an OK init result.
- Earned achievements show in the Steam overlay; stats show in the Steamworks stats page after `storeStats()`.
- Cloud saves sync between two machines on the same account.
- Exported build launched from the Steam client (not directly) works on each OS.
- No `steam_appid.txt`, debug reset calls or credentials in the shipped depot.

## Common mistakes

- Forgetting `run_callbacks()`, so callbacks never fire.
- Achievement API names that do not match Steamworks, or unpublished Steamworks changes.
- Mixing GodotSteam versions between editor and export templates.

## Output

- The autoload script and any code changes.
- Steamworks settings the developer must make (achievements, stats, cloud), listed step by step.
- Build scripts and the upload command, and a test checklist.
