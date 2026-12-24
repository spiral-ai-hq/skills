---
name: godot3-maintenance
description: Maintains and fixes games built on Godot 3.x without porting them to Godot 4, using GDScript 1 syntax (export, onready, yield, setget, string-based connect), Godot 3 physics such as KinematicBody2D and move_and_slide, matching export templates, GLES2 and GLES3 renderers, and headless command-line exports. Use when a user has a Godot 3 project to patch, needs a bug fix or small feature in Godot 3.5 or 3.6, gets export template version errors, must rebuild for a store update, or asks whether to stay on Godot 3 or port to Godot 4.
---

# Godot 3.x Maintenance

Keeps a shipped Godot 3 game building and patched, with small safe changes and no accidental Godot 4 syntax.

## When to use

- Bug fixes, store updates or small features in a Godot 3.x project.
- Export failures after a machine or template change.
- Deciding whether a port to 4.x is worth it.

## When not to use

- A planned port to Godot 4 (that is a migration project with its own plan; Godot 4 includes a project converter, but large manual work follows).
- New projects; start them on the current Godot release.

## Before you start

- Find the exact engine version: `config_version=4` in `project.godot` means a 3.x project; the editor title bar or `godot --version` gives the exact version (for example `3.5.3.stable`). Ask whether it is the standard or Mono (C#) build.
- Use exactly that editor version. Opening the project in a newer 3.x is usually fine but changes files; opening it in 4.x converts it. Never open it in Godot 4 by accident.
- Get the export presets (`export_presets.cfg`), target platforms and store requirements (for example the Android target API level Google Play currently requires). Check whether the latest 3.x release meets those requirements; read the Godot release notes and the platform's current rules.
- Make sure the project is in version control and the current build is reproducible before changing anything.

## Workflow

### 1. Pin the toolchain

- Download the matching editor and export templates from the Godot download archive. Templates must match the editor version exactly (for example `3.5.3.stable`), or export fails with a template version error.
- Templates install to the editor's templates folder under `<version>`; the editor's Manage Export Templates dialog shows what is installed.
- For Android: the JDK, Android SDK and debug keystore paths in Editor Settings must match what that version supports; read that version's "Exporting for Android" docs page.

### 2. Write GDScript 1, not GDScript 2

| Godot 3.x (use) | Godot 4.x (do not use here) |
|---|---|
| `export var speed = 200` | `@export var speed = 200` |
| `onready var label = $Label` | `@onready var label = $Label` |
| `yield(get_tree().create_timer(1.0), "timeout")` | `await get_tree().create_timer(1.0).timeout` |
| `$Button.connect("pressed", self, "_on_pressed")` | `$Button.pressed.connect(_on_pressed)` |
| `var hp setget set_hp` | property `set(value):` blocks |
| `tool` | `@tool` |
| `KinematicBody2D` with `velocity = move_and_slide(velocity, Vector2.UP)` | `CharacterBody2D` with `velocity` property and `move_and_slide()` |
| `Spatial`, `KinematicBody` | `Node3D`, `CharacterBody3D` |
| `rand_range(a, b)` | `randf_range(a, b)` |
| `instance()` | `instantiate()` |

When reading online answers, check which version they are for.

### 3. Make small, safe fixes

- Reproduce the bug in the pinned editor first and note the steps.
- Change the fewest files. Scene files (`.tscn`) change a lot on save; review the diff and revert unrelated churn.
- Keep signal connections in the same style the project uses (editor-connected or code-connected).
- For physics bugs, check `Physics FPS`, collision layers and masks, and `move_and_slide` arguments (`up_direction`, `stop_on_slope`, `max_slides`).
- For rendering issues, note the renderer: GLES3 or GLES2 (GLES2 is used for older devices and web). Some features exist only in GLES3.

### 4. Export from the command line

```bash
godot --path . --export "Windows Desktop" build/game.exe
godot --path . --export-debug "Android" build/game-debug.apk
```

The preset names must match `export_presets.cfg`. In 3.x, `--no-window` works only on Windows; on Linux CI, use the 3.x headless or server build, or run under a virtual display. Check the "Command line tutorial" page in the docs for the exact version. `--export-release` is a Godot 4 flag and does not exist in 3.x.

### 5. Port or stay

Stay on 3.x when the game is finished and only needs patches, the project relies on GLES2 for low-end or web targets, or there is a lot of C# or plugin code tied to 3.x. Consider porting when a platform requirement cannot be met by any 3.x release, or long-term feature work is planned. Give the user the trade-off; do not start a port without their decision.

## Checks

- The project opens in the pinned editor without converting or rewriting unrelated files.
- No Godot 4 syntax in changed scripts (search for `@export`, `@onready`, `await`, `.connect(` with a callable).
- Export succeeds for every shipped preset with the matching templates.
- Fixed bug no longer reproduces; a quick play of the main flow shows no new errors in the Output and Debugger panels.
- Save files from the previous release still load.

## Common mistakes

- Opening the project in Godot 4, which converts it.
- Mismatched editor and template versions.
- Copying Godot 4 code from tutorials.
- Committing editor-generated churn in `.tscn` and `.import` files with the fix.

## Output

- The fix as a minimal diff, with the exact engine version used.
- Export commands and results per platform.
- Any platform requirement 3.x cannot meet, flagged for the user's decision.
