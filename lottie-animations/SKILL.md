---
name: lottie-animations
description: Reads, edits and slims Lottie JSON animations exported from After Effects with Bodymovin or other tools, covering the file structure (layers, shapes, keyframes, assets, markers), color and text edits, trimming and speed changes, file size reduction, dotLottie packaging, and checking features against what lottie-web, lottie-android and lottie-ios render. Use when the user asks to change colors or timing in a Lottie file, shrink a large animation JSON, fix an animation that renders on web but not on iOS or Android, convert to .lottie, or explain what is inside a Lottie file.
---

# Lottie animations

Edit Lottie JSON directly, keep it small, and make sure every player the app uses can render it.

## When to use

- Changing colors, text, timing or size in an existing Lottie file.
- Reducing file size before shipping.
- Debugging a file that looks wrong on one platform.

## When not to use

- Designing new motion from scratch; that is After Effects or a Lottie editor's job.
- Rive or other runtime formats.

## Before you start

- Ask which players will render the file (lottie-web with SVG, canvas or HTML renderer; lottie-android; lottie-ios; others) and their versions.
- Check the Airbnb Lottie "Supported Features" table for those players; support differs by platform and version.
- Keep the original file; work on a copy.

## Workflow

1. Read the top level keys: `v` (exporter version), `fr` (frame rate), `ip` and `op` (in and out frames), `w` and `h` (size), `layers`, `assets` (images and precomps), `markers`, optional `fonts` and `chars`.
2. Layers (`layers[]`): `ty` gives the type: 0 precomp, 1 solid, 2 image, 3 null, 4 shape, 5 text. Each layer has `ip`, `op`, `st` (start time), `ks` (transform: `a` anchor, `p` position, `s` scale, `r` rotation, `o` opacity), optional `parent`, `masksProperties` and matte settings (`tt`).
3. Properties: static values look like `{"a": 0, "k": [100, 100]}`; animated ones `{"a": 1, "k": [ {"t": 0, "s": [0], "o": {...}, "i": {...}}, ... ]}` where `t` is the frame, `s` the start value, and `o` and `i` the easing handles.
4. Shapes (`shapes[]` on shape layers): `gr` group, `rc` rectangle, `el` ellipse, `sh` path, `fl` fill, `st` stroke, `gf` and `gs` gradients, `tr` group transform, `tm` trim paths, `rp` repeater. Colors are RGBA arrays from 0 to 1, for example `[1, 0.42, 0.2, 1]`.
5. Recolor: walk every `fl` and `st` item and replace matching `c.k` values. Animated colors keep values in each keyframe's `s`.

```python
import json

def hex_to_rgba(h):
    h = h.lstrip("#")
    return [round(int(h[i:i+2], 16) / 255, 4) for i in (0, 2, 4)] + [1]

def walk(node, fn):
    if isinstance(node, dict):
        fn(node)
        for v in node.values(): walk(v, fn)
    elif isinstance(node, list):
        for v in node: walk(v, fn)

old, new = hex_to_rgba("#ff6b33"), hex_to_rgba("#2255ff")
def recolor(n):
    if n.get("ty") in ("fl", "st") and n.get("c", {}).get("a") == 0:
        if [round(x, 2) for x in n["c"]["k"][:3]] == [round(x, 2) for x in old[:3]]:
            n["c"]["k"] = new

data = json.load(open("in.json"))
walk(data, recolor)
json.dump(data, open("out.json", "w"), separators=(",", ":"))
```

6. Timing: to speed up, scale every `t`, `ip`, `op` and `st` by the same factor, or change `fr` only if the player respects it. To trim, change the root `ip` and `op`.
7. Slim the file:
   - Write compact JSON (no spaces) and round floats to 2 or 3 decimals.
   - Remove unused assets and hidden layers (`hd: true`) that are not referenced.
   - Replace embedded base64 raster images (`assets[].p` starting with `data:`) with vectors or smaller images; they are often most of the size.
   - Keep layer names (`nm`) that code uses for dynamic properties or text replacement; others can be shortened.
   - Package as dotLottie (`.lottie`, a zip with a manifest) if the players support it. Check the dotLottie docs for tooling.
8. Check before shipping: play the result in each target player (lottie-web demo page, the Android and iOS sample apps, or the app itself), at the real display size.

## Checks / Common mistakes

- Expressions: exported After Effects expressions run only in lottie-web, and not in every renderer. Bake them to keyframes before export for mobile.
- Effects, blend modes, some mattes and merge paths have partial support. lottie-android needs merge paths turned on in code and still has limits.
- Text layers need the font available, or glyphs exported as shapes.
- Rounding too hard causes jitter in paths; compare before and after visually.
- Images referenced by path (`u` and `p`) must ship alongside the JSON.

## Output

- The edited file, what changed, before and after file size, and which players it was checked in.
- Any features that will not render on a target player, with the suggested change.
