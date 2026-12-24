---
name: logic-pro-session
description: "Guides work inside Apple Logic Pro step by step: building a session template with track stacks, aux buses and naming, gain staging before plugins, plugin order per stack, and stem and mix bounces with stated sample rate, bit depth and tails, giving menu paths and key commands since Logic has no scripting API. Use when the user says \"set up my Logic session\", \"Logic Pro template\", \"track stacks\", \"how do I route a reverb bus in Logic\", \"gain staging in Logic\", \"export stems from Logic\" or \"bounce my mix in Logic\"."
---

# Logic Pro session

Use this when someone is working in Logic Pro (Mac) and wants a session organised, routed, gain-staged or bounced. Logic cannot be driven by a script, so you give exact clicks and key commands and the user does them.

## Inputs to ask for

1. Logic version (Logic Pro > About Logic Pro): 10.x or 11.x. Menu names below are for Logic Pro 10.7 and later; say if a step differs on their version.
2. The job: record, produce/arrange, mix, or prepare stems for a mix engineer, label or sync library.
3. The track list (or a screenshot of the Mixer, `X`) and the sample rate of the project (File > Project Settings > Audio).
4. Whether "Show Advanced Tools" is on (Logic Pro > Settings/Preferences > Advanced). Several steps below need it on; ask them to turn it on.

Key commands below are Logic's default set. If one does nothing, the user may have a custom set: Logic Pro > Key Commands > Edit (`Option-K`) shows and searches them.

## Steps

1. **Name and colour first.** Double-click each track name to rename it (short and consistent: `KICK In`, `KICK Out`, `BASS DI`, `GTR L`, `VOX Lead`). Colour by family: open the colour palette with `Option-C` and keep one colour per family (drums, bass, keys, guitars, vocals, FX). Consistency matters more than which colours.
2. **Group families into Track Stacks.** Select the family's tracks, then Track > Create Track Stack (`Shift-Command-D`) and choose:
   - **Summing Stack** when the family should be processed together (drums, backing vocals); it creates an aux the tracks sum into.
   - **Folder Stack** when you only want to tidy and fold tracks (MIDI layers, alternate takes).
3. **Create shared effect buses.** On one channel strip, click an empty Send slot and choose a free Bus; Logic creates an Aux. Rename the aux (`VERB Plate`, `VERB Room`, `DLY 1/4`), insert the effect at 100% wet (mix control fully wet), and send other tracks to the same bus. Set sends post-fader (default) unless you want a cue mix.
4. **Add a print/record track** if the user prints stems or the mix inside the session: create an audio track (`Option-Command-N`) whose input is the bus or Output you want to record.
5. **Save as a template.** File > Save as Template… lets them start the next project from it.

## Gain staging (before plugins)

1. Put a Gain plugin (Utility > Gain) or use the channel strip's Gain in the first insert slot, or set clip gain in the region inspector, so each channel peaks roughly around −18 to −12 dBFS on the channel meter with faders at 0 dB. Many analog-modelled plugins expect about −18 dBFS RMS as their nominal level.
2. Check the Summing Stack and bus levels the same way; nothing should clip (red peak) anywhere, including the Stereo Out. In Logic's 32-bit floating-point mixer, internal overs are not lost until a fixed-point stage, but plugins and the output are, so stay clear.
3. Only then add processing. Default plugin order per stack (adjust by taste, tell the user why):

| Family | Insert order |
|---|---|
| Drums (per track) | Gain → Noise Gate (toms) → Channel EQ (high-pass, cuts) → Compressor → saturation |
| Drum stack | Channel EQ → Compressor (bus glue) → optional parallel crush on a send |
| Bass | Gain → Channel EQ → Compressor → saturation/amp |
| Vocals | Gain → pitch correction (Flex Pitch is region-based, not an insert) → Channel EQ (high-pass) → DeEsser 2 → Compressor → Channel EQ (tone) |
| Effect aux | Channel EQ (high- and low-pass the return) → effect at 100% wet |

## Bouncing a mix

1. Set the cycle range (`C` toggles Cycle) from bar 1 (or the first note) to past the last reverb tail; leave at least 2 seconds.
2. File > Bounce > Project or Section (`Command-B`). Destination PCM; File Format WAV; Resolution 24 bit (or 32-bit float if the mastering engineer asks); Sample Rate = the project's rate; Normalize Off; Dithering None at 24-bit (use dither only when reducing to 16-bit, and only once, at the final stage). Mode Offline is faster; Realtime is needed if external hardware is in the chain.
3. Name: `<Artist>_<Song>_Mix_v<NN>_<rate>k_<bits>b.wav`.

## Exporting stems

- Each track or stack as its own file: File > Export > All Tracks as Audio Files (`Shift-Command-E`). Turn on "Bypass Effect Plug-ins" only if the receiver wants dry stems; include "Include Volume/Pan Automation" for printed mix stems; set "Include Audio Tail" so reverbs ring out.
- Bus-based stems (drums, bass, music, vocals, FX): solo each Summing Stack or bus in turn and bounce with the same settings, or route stacks to print tracks and record them in one pass.
- All stems start at the same position (bar 1 or the project start) so they line up when imported; same sample rate and bit depth as the mix.
- Check: import the stems into a new project, set faders to 0 dB, and confirm the sum sounds like the mix (null test against the mix bounce if they were printed with the same processing).

## Output format

Give the user a checklist they tick in Logic:

```
SESSION: <song>  Logic 11.1  48 kHz / 24-bit   Job: mix + stems
[ ] Tracks renamed and coloured by family
[ ] Stacks: DRUMS (Summing), BASS (Summing), KEYS (Folder), VOX BGV (Summing)
[ ] Aux buses: VERB Plate (Bus 1), VERB Room (Bus 2), DLY 1/4 (Bus 3)
[ ] Gain staged: every channel peaks ≈ −18 to −12 dBFS, no overs on stacks or Stereo Out
[ ] Plugin chains in the order above
[ ] Mix bounced: WAV, 24-bit, 48 kHz, no normalize, 2 s tail → Artist_Song_Mix_v03_48k_24b.wav
[ ] Stems exported: DRUMS, BASS, KEYS, GTR, VOX, BGV, FX — all from bar 1, same format
[ ] Stem sum checked against the mix
```

For each move in a reply, give: the menu path, the key command, and what the user should see when it worked.
