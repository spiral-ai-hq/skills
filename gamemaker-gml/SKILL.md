---
name: gamemaker-gml
description: Writes and reviews GameMaker Language (GML) code for GameMaker projects, covering objects and their events (Create, Step, Draw, Draw GUI, Alarm, Clean Up), structs and constructors, methods, arrays, collisions with place_meeting, instance_place and move_and_collide, the with statement, data structures and surfaces with proper cleanup, and performance profiling. Use when a user asks for GML code, a GameMaker script, player movement, collision code, a state machine, save and load in GameMaker, fixing a GameMaker bug or memory leak, or speeding up a slow GameMaker game.
---

# GameMaker Language (GML)

Writes GML that fits GameMaker's event model and avoids the common leaks and slow patterns.

## When to use

- Gameplay code in GameMaker: movement, collisions, states, spawning, UI.
- Converting old GML (scripts as resources, `ds_map` everywhere) to structs and functions.
- Fixing slowdowns, leaks or event-order bugs.

## When not to use

- GameMaker visual scripting (GML Visual) unless the user asks for code equivalents.
- Engines other than GameMaker.

## Before you start

- Ask for the GameMaker version (IDE and runtime, shown in Help > About). Structs, methods and `function` declarations need 2.3 or later; some functions, such as `move_and_collide`, were added in later releases. Check the GameMaker Manual for the user's version when unsure a function exists.
- Ask which objects, rooms and layers exist, and the collision setup (object masks or tile layers).
- Ask for the target platforms; file access and some functions differ by platform.

## Workflow

### 1. Put code in the right event

| Event | Use for |
|---|---|
| Create | Initialize instance variables. Every variable read later must be set here. |
| Step (Begin, Step, End) | Input, movement, logic, once per frame. |
| Draw | Drawing in the room. Adding a Draw event replaces default sprite drawing; call `draw_self()` to keep it. |
| Draw GUI | HUD and menus in screen space. |
| Alarm[n] | Timers: `alarm[0] = game_get_speed(gamespeed_fps) * 2;` |
| Destroy | Effects on destruction. |
| Clean Up | Free memory: data structures, surfaces, buffers. Runs on destroy and on room end. |

### 2. Variables and scope

- `var x_speed = 2;` is local to the event or function.
- Instance variables are set without `var` (usually in Create).
- Globals: `global.score = 0;`. Keep them few.
- Macros: `#macro TILE 16`.

### 3. Structs, constructors and methods

```gml
function Inventory() constructor {
    items = [];
    static add = function(_item) {
        array_push(items, _item);
    };
    static count = function() {
        return array_length(items);
    };
}

inv = new Inventory();
inv.add({ name: "key", qty: 1 });
```

Prefer structs and arrays over `ds_map` and `ds_list`; they are garbage collected. Use `static` for methods so they are not copied per instance.

### 4. Movement and collisions

Pixel-safe horizontal and vertical movement with a collision object:

```gml
var _h = (keyboard_check(vk_right) - keyboard_check(vk_left)) * move_speed;
if (place_meeting(x + _h, y, obj_wall)) {
    while (!place_meeting(x + sign(_h), y, obj_wall)) x += sign(_h);
    _h = 0;
}
x += _h;
// repeat for y with vertical speed
```

- `instance_place(x, y, obj)` returns the instance hit, or `noone`.
- `place_meeting` can take a tilemap ID or an array of objects and tilemaps in recent versions; check the manual.
- `move_and_collide(hspd, vspd, obj_wall)` handles sliding in versions that include it.
- Collision checks use the sprite's collision mask; set masks in the Sprite editor.

### 5. Working with instances

- Create: `instance_create_layer(x, y, "Instances", obj_bullet)` or `instance_create_depth(x, y, depth, obj)`.
- `with (obj_enemy) { hp -= 1; }` runs the block for every instance; inside, `other` is the caller.
- Check `instance_exists(target)` before reading a stored instance.

### 6. State machine

```gml
state = "idle";            // Create
switch (state) {           // Step
    case "idle": if (_h != 0) state = "run"; break;
    case "run":  if (_h == 0) state = "idle"; break;
}
```

Or store a method per state: `state = state_idle; state();`.

### 7. Save and load

Use `json_stringify(struct)` and `json_parse(string)` with buffers or `file_text_*` functions. Save only data, not instance IDs.

### 8. Memory and performance

- Every `ds_*_create`, `surface_create` and `buffer_create` needs a matching destroy or free in Clean Up.
- Surfaces can be lost at any time: check `surface_exists(surf)` before drawing, and recreate if needed.
- Avoid `with` over all instances and collision checks every frame when a spatial check or alarm would do.
- Reduce texture swaps by grouping sprites into texture groups.
- Frame-rate independent movement: scale by `delta_time / 1000000 * target_fps`, or keep a fixed game speed.
- Profile with the Debugger's Profile view in debug mode (F6).

## Checks

- Every variable used in Step or Draw is initialized in Create.
- Every created data structure or surface is freed.
- No `instance_find` or full `with` loops in hot paths without need.
- Code runs in the debugger with no errors; `show_debug_message` calls removed or guarded.
- Collision code tested against corners and fast movement.

## Common mistakes

- Drawing in Step, or input logic in Draw.
- A Draw event without `draw_self()`, making the sprite vanish.
- Comparing reals for equality after floating-point math; use a tolerance.
- Forgetting that `room_restart` and room changes destroy non-persistent instances.

## Output

- GML code grouped by object and event, ready to paste.
- Notes on any new objects, sprites, masks or layers to create, and version requirements.
