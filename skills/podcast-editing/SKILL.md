---
name: podcast-editing
description: Edits podcast audio from a timestamped transcript using ffmpeg. Builds a cut list, removes filler words and long pauses, joins segments with short crossfades, normalizes loudness to -16 LUFS integrated with a two-pass loudnorm filter, adds chapter markers, and exports MP3 or M4A with metadata. Use when someone asks to edit a podcast episode, cut audio from a transcript, remove ums and uhs, normalize podcast loudness, hit -16 LUFS, add chapters, or batch process episodes with ffmpeg.
---

# Transcript-Based Podcast Editing with ffmpeg

Turns raw episode audio and a transcript into an edited, loudness-normalized file with chapters.

## When to use / When not to use

- Use for: spoken-word episodes, interviews, cutting by transcript, loudness and chapter work, batch processing.
- Not for: music mixing, noise repair of badly damaged audio (use a dedicated restoration tool), or video editing beyond copying audio out.

## Before you start

- Check `ffmpeg -version`. Ask for the source files (WAV or FLAC preferred), sample rate, and whether hosts were recorded on separate tracks.
- Ask for a transcript with word-level timestamps (from the user's transcription tool, or a local speech-to-text model). Keep guest audio and transcripts local; do not upload them to third-party services without the user's consent.
- Ask for the target: stereo or mono, MP3 or M4A, bitrate, and the host platform's loudness guidance. -16 LUFS integrated with a true peak near -1 dBTP is a common target for stereo podcasts; some guidance suggests about -19 LUFS for mono. Confirm with the user.
- Work on copies; never overwrite the originals.

## Workflow

1. **Inspect the source.**
   ```bash
   ffprobe -hide_banner raw.wav
   ffmpeg -i raw.wav -af ebur128=peak=true -f null - 2>&1 | tail -n 12
   ```
2. **Build the cut list from the transcript.** Mark ranges to remove: false starts, off-topic sections, filler words ("um", "uh", repeated "like", "you know"), and pauses longer than about 1.5 seconds (shorten to about 0.5 s rather than removing). Present the list as a table with start, end, reason and the text, and let the user approve before cutting. Leave fillers that carry meaning or rhythm.
   Pad each cut by about 30 to 50 ms and snap to quiet points so words are not clipped.
3. **Convert removals to keep ranges.** Write an ffmpeg concat list (`keep.txt`):
   ```
   file 'raw.wav'
   inpoint 0.000
   outpoint 62.480
   file 'raw.wav'
   inpoint 63.120
   outpoint 141.900
   ```
   ```bash
   ffmpeg -f concat -safe 0 -i keep.txt -c:a pcm_s24le edited.wav
   ```
   For many cuts with crossfades, use `atrim` and `asetpts=PTS-STARTPTS` per segment, joined with `acrossfade=d=0.02`, in a `-filter_complex` script file (`-filter_complex_script` in older ffmpeg; newer versions accept `-/filter_complex file`; check `ffmpeg -h full` for your version).
4. **Listen to every cut.** Export short clips around each edit point, or give the user the timestamps of each cut in the new file, to check for clipped words and clicks.
5. **Optional cleanup.** Gentle high-pass for rumble (`highpass=f=80`), and light compression only if levels vary a lot. Keep processing light.
6. **Loudness, two-pass.**
   Pass 1, measure:
   ```bash
   ffmpeg -i edited.wav -af loudnorm=I=-16:TP=-1.5:LRA=11:print_format=json -f null - 2>&1 | tail -n 14
   ```
   Pass 2, apply with the measured values:
   ```bash
   ffmpeg -i edited.wav -af loudnorm=I=-16:TP=-1.5:LRA=11:measured_I=-23.1:measured_TP=-4.2:measured_LRA=7.8:measured_thresh=-33.4:offset=0.3:linear=true -ar 48000 normalized.wav
   ```
   Replace the example measured values with the ones from pass 1. loudnorm resamples internally, so set the output rate with `-ar`.
7. **Verify.** Run the `ebur128` measurement again. Integrated loudness should be within about 1 LU of the target and true peak below the ceiling.
8. **Chapters.** Write `chapters.txt` in ffmetadata format, with times in the edited file:
   ```
   ;FFMETADATA1
   title=Episode 42: Example Title
   artist=Show Name

   [CHAPTER]
   TIMEBASE=1/1000
   START=0
   END=95000
   title=Intro

   [CHAPTER]
   TIMEBASE=1/1000
   START=95000
   END=1260000
   title=Interview
   ```
9. **Encode with metadata and chapters.**
   ```bash
   ffmpeg -i normalized.wav -i chapters.txt -map 0:a -map_metadata 1 -map_chapters 1 \
     -c:a libmp3lame -b:a 128k -id3v2_version 3 episode-42.mp3
   ffmpeg -i normalized.wav -i chapters.txt -map 0:a -map_metadata 1 -map_chapters 1 \
     -c:a aac -b:a 128k episode-42.m4a
   ```
   Some hosts use their own chapter format (for example a JSON chapters file in the RSS feed); check the host's docs.
10. **Final check.** `ffprobe -show_chapters episode-42.mp3`, play the start, every chapter boundary and the end.

## Checks / Common mistakes

- Cutting from a transcript without listening: timestamps drift by tens of milliseconds.
- Single-pass loudnorm on speech, which can pump; use two-pass.
- Normalizing before editing, then editing again.
- Chapter times taken from the raw file instead of the edited one.
- Encoding an MP3 from an MP3; keep WAV until the last step.
- Removing every pause so speech sounds rushed.

## Output

- The approved cut list and the concat or filter script used.
- The final audio file(s), with measured integrated loudness and true peak.
- The chapters file and a list of chapter times.
- Notes on any edit points the user should listen to.
