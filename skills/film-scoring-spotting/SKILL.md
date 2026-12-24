---
name: film-scoring-spotting
description: Spots a picture cut and plans the music cues for a film, series, ad or game cinematic, producing a spotting sheet with cue numbers, SMPTE timecodes, hit points, tempos that land hits on beats, theme map and a brief per cue. Use when the user says "spotting session", "spot this cut", "spotting notes", "cue list for my film", "where should the music go", "hit points" or "click tempo to hit this cut".
---

# Film scoring spotting

Use this when a composer, director or music editor has a locked (or nearly locked) cut and needs a plan for where music starts, stops and what each cue does.

## Inputs to ask for

1. The cut's timing: an EDL (CMX 3600), a marker list exported from the NLE or DAW (Premiere, Avid, Resolve, Pro Tools markers as CSV/TXT), or timecodes with scene notes.
2. The frame rate and timecode mode: 23.976, 24, 25, 29.97 drop-frame (`;` separator) or non-drop, 30. Ask the picture start timecode (often `01:00:00:00`) and whether there are reels.
3. The director's notes and references (temp score, reference tracks) and anything already agreed (source music, licensed songs).
4. Format and delivery: feature, episode, 30/60 s ad, game cinematic; whether dialogue is final.

If only a video file is available, ask the user to read timecodes from the player with a burned-in timecode, or to export markers; do not guess timings.

## Steps

1. **Read the cut into scenes.** List each scene with start and end timecode, location, characters and what changes emotionally. For an EDL, each event line gives record in/out timecodes (the last two timecodes on the line); use those, not source timecodes.
2. **Decide music / no music per scene**, with one line of why (tension, transition, character, pace, silence as a choice). Mark source music (diegetic, heard by characters) separately from score.
3. **Number the cues** as reel + M + number: `1M1`, `1M2`, `2M1` (reel 2, cue 1). For a single-reel piece, use `1M1…`. Ads often use `M1, M2`. Keep numbers stable; an inserted cue becomes `1M2A`.
4. **Set each cue's in and out.** Start and end timecodes, length (`end − start`, in seconds and frames), and the entry and exit style: hard in, soft/fade in, sneak under dialogue, sting, segue to next cue, button end, ring out, cut to silence.
5. **Mark hit points.** For each cue list the frames that music must acknowledge: picture cuts, actions (door slam, punch, reveal), dialogue lines it must land after or avoid. Give each hit its timecode and its offset from cue start in seconds.
6. **Work out a tempo that lands the hits.**
   - Seconds per beat = 60 / BPM. Frames per beat = fps × 60 / BPM (e.g. 24 fps at 120 BPM = 12 frames, the "12-0 click").
   - For a hit at offset `t` seconds to fall on beat `n` (counting the cue start as beat 0): BPM = 60 × n / t. Try whole beats n that give a tempo in the cue's intended range, and pick the one where the other hits fall within ±2 frames of a beat or a half beat.
   - If no single tempo lands the main hits, propose a tempo map (a change at a bar line before the hit) or a free-time/rubato section with a hit cued by a downbeat after a fermata. Show the hit error in frames for each option.
   - Pro Tools, Logic, Cubase and Digital Performer can all fit a tempo to hit points; say which tool's feature to use if the user names one, otherwise give the numbers.
7. **Map the themes.** Name each theme or motif (character, place, idea), list the cues where it appears and how it develops (instrumentation, harmony, mode, tempo) so it evolves rather than repeats. Flag a theme that appears fewer than twice (may not register) or in almost every cue (may wear out).
8. **Leave room for dialogue and sound.** For each cue mark dialogue spans; suggest register and density that avoid the voice's range (roughly 300 Hz–3 kHz carries intelligibility), and where the sound design or silence should lead instead of music.
9. **Check the whole.** Total music minutes vs runtime, the longest stretch without music, adjacent cues less than ~5 seconds apart (consider merging), and the energy curve across the film.

## Output format

Spotting sheet:

| Cue | Start TC | End TC | Length | Scene | Purpose | In | Out | Hits (TC – description) | Source/Score |
|---|---|---|---|---|---|---|---|---|---|
| 1M1 | 01:00:12:08 | 01:01:47:20 | 1:35.5 | Opening, city at dawn | Set world, introduce Ana's theme | Fade in under logos | Segue to 1M2 | 01:00:58:03 title card; 01:01:30:12 cut to Ana | Score |

Then one brief per cue:

```
1M1 "Dawn"          01:00:12:08 – 01:01:47:20 (1:35.5)
Purpose: establish the city's loneliness; first statement of Ana's theme at the cut to her.
Tempo: 76 BPM (24 fps: 18.95 frames/beat). Hits: title card = beat 58 (+0 fr), cut to Ana = beat 99 (+1 fr).
Key / mode: D Dorian, moving to F major at the cut to Ana.
Instrumentation: strings, celesta, low synth pad; no percussion until 1M2.
Energy curve: 2 → 4 (of 10), peak at the cut, falls to 3 for the segue.
Dialogue: none. Sound design: traffic bed leads in the first 10 s.
Notes from director: "not sad, just alone"; temp: avoid copying the reference's melody.
```

Close with the theme map table (theme, cues, development) and a list of open questions for the director.

## Rules

- Timecode arithmetic must use the stated frame rate; with 29.97 drop-frame, convert to frame counts (frames 00 and 01 are skipped each minute except every tenth minute) before subtracting.
- Do not reproduce a temp track's melody; describe its function instead.
