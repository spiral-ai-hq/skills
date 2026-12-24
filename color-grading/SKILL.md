---
name: color-grading
description: Guides video color grading and automates parts of it, including reading scopes (waveform, parade, vectorscope), converting log footage with LUTs or color space transforms, shot matching, applying LUTs with ffmpeg, and scripting DaVinci Resolve with its Python API to apply LUTs, CDL values and grades across timeline clips. Use when a user asks to grade footage, match shots from different cameras, apply a .cube LUT, convert S-Log, V-Log or LogC to Rec.709, batch-apply grades in DaVinci Resolve, or write a Resolve script.
---

# Color Grading

Helps grade footage in a repeatable order, and scripts the repetitive parts in DaVinci Resolve or ffmpeg.

## When to use

- Converting log footage to a display space and balancing shots.
- Matching cameras or shots in a scene.
- Batch tasks: apply a LUT or CDL to many clips, render LUT previews.

## When not to use

- Final grading decisions for broadcast or cinema delivery without a calibrated display; say that a colorist with a calibrated monitor should sign off.

## Before you start

- Camera and log format for each source (for example Sony S-Log3, Panasonic V-Log, ARRI LogC), and the delivery target (usually Rec.709 gamma 2.4 for SDR, or an HDR standard).
- Resolve version and edition. The scripting README, with the exact API, ships with Resolve: on macOS in `/Library/Application Support/Blackmagic Design/DaVinci Resolve/Developer/Scripting/`, with equivalents on Windows and Linux. Read it; API calls change between versions. External scripting (from outside the app) may require the Studio edition; the README says what each edition allows.
- LUTs: use the camera maker's official conversion LUTs, not random downloads, for technical transforms.

## Grading order

1. **Normalize:** convert log to the working or display space with a Color Space Transform or the maker's LUT.
2. **Balance:** set black and white levels on the waveform, then neutralize color casts with the parade (neutral objects should line up across R, G, B).
3. **Match:** match shots in a scene to a hero shot.
4. **Look:** apply the creative look once balanced, often on a shared group or timeline node.
5. **Check:** legal levels for delivery, skin tones near the vectorscope skin line.

## Shot matching

- Grab a still of the hero shot and use split-screen or wipe.
- Match in order: black level, white level, contrast, then color balance in shadows, mids and highlights, then saturation.
- Compare scopes, not just the picture. Match skin first; audiences notice skin before backgrounds.

## ffmpeg

```
ffmpeg -i in.mov -vf "lut3d=file=SLog3_to_709.cube" -c:v prores_ks -profile:v 3 -c:a copy out.mov
```
- Scopes as video: `-vf waveform`, `-vf vectorscope` for quick checks.
- Tag color metadata on output (`-color_primaries`, `-color_trc`, `-colorspace`) to match the actual content, or players will guess.
- Check the ffmpeg filter docs for `lut3d`, `colorspace` and `zscale` options in the installed build.

## Resolve scripting (Python)

```python
import DaVinciResolveScript as dvr
resolve = dvr.scriptapp("Resolve")
project = resolve.GetProjectManager().GetCurrentProject()
timeline = project.GetCurrentTimeline()
for item in timeline.GetItemListInTrack("video", 1):
    item.SetLUT(1, "/path/to/SLog3_to_709.cube")  # node index, LUT path
```
- Set `RESOLVE_SCRIPT_API`, `RESOLVE_SCRIPT_LIB` and `PYTHONPATH` as the README describes, or run the script from Resolve's console or Scripts menu.
- Other useful calls listed in the README: `SetCDL` for slope, offset, power and saturation per node; applying a saved grade from a DRX file to a list of clips; `project.RefreshLUTList()` after adding LUT files.
- The node must exist in the clip's node graph before setting a LUT on it.
- Test on a duplicate timeline first.

## Checks / Common mistakes

- Double conversion: applying a log LUT to footage already in Rec.709, or both a CST and a LUT.
- Data levels vs video levels mismatch causes crushed or lifted blacks.
- Grading on an uncalibrated laptop screen; note this limitation.
- Gamma shifts on export, often from wrong color tags or player handling. Check the export in more than one player.
- Clipping highlights during balance; watch the waveform ceiling.

## Output

The grading plan per scene, scripts or ffmpeg commands used, a list of clips changed, before and after stills with scopes, and any items that need a colorist's review on a calibrated monitor.
