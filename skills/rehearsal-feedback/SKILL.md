---
name: rehearsal-feedback
description: Reviews a recorded talk or presentation rehearsal (video or audio) and gives structured coaching feedback, including time spent per slide against the time budget, speaking pace in words per minute, filler words and long pauses, unclear or jargon-heavy passages, and opening and closing strength, using local transcription with word timestamps (for example Whisper) and ffmpeg. Use when someone shares a rehearsal recording and asks "how did my practice talk go", "am I over time", "count my ums", "which slides am I rushing", or wants feedback before a conference talk, pitch or presentation.
---

# Rehearsal Feedback

Turn a rehearsal recording into specific, timed feedback the speaker can act on before the real talk.

## When to use
- A practice recording of a talk, pitch, lecture or demo, with or without the slide deck.

## When not to use
- Live coaching during the talk, or voice and speech therapy needs (refer to a qualified speech professional).

## Before you start
Ask for:
1. The recording file (mp4, mov, m4a, wav) and the deck (PDF or slides) if available.
2. The time limit, audience, and the talk's one main message.
3. Slide change times if the user has them (presenter tool logs or notes). If not, you will estimate them.
4. Language and accent context, so filler and pace notes are fair.

Recordings are personal data. Transcribe locally; do not upload them to third-party services unless the user agrees.

## Workflow
1. **Extract audio.**
   ```bash
   ffmpeg -i rehearsal.mp4 -vn -ac 1 -ar 16000 rehearsal.wav
   ffprobe -v error -show_entries format=duration -of csv=p=0 rehearsal.wav
   ```
2. **Transcribe with word timestamps** (openai-whisper, runs locally):
   ```bash
   whisper rehearsal.wav --model small --language en --word_timestamps True --output_format json
   ```
   Larger models are more accurate but slower. Check `whisper --help` for the installed version's options. Whisper tends to drop filler words; note this and listen to spot-check.
3. **Find slide boundaries.**
   - Best: the user's slide change times.
   - For a screen recording, detect scene changes:
     ```bash
     ffmpeg -i rehearsal.mp4 -vf "select='gt(scene,0.3)',showinfo" -f null - 2>&1 | grep pts_time
     ```
     Tune the threshold; animations and video cause false changes.
   - Else match transcript text to each slide's title and notes.
4. **Compute per slide:** start, end, duration, words, words per minute. Compare with a time budget (talk length divided by slide weight, or the user's plan).
5. **Pace.** Overall words per minute and per-slide outliers. Flag sudden speed-ups (often rushing through hard content) and very slow sections. Describe pace relative to the speaker's own average rather than a universal target.
6. **Fillers and pauses.** Count "um", "uh", "like", "you know", "so", "basically", "actually" per minute, with timestamps. Gaps between words longer than about 2 seconds may be lost places or good deliberate pauses; listen to decide.
7. **Clarity.** Mark long sentences, undefined acronyms, jargon for the stated audience, and places where speech contradicts the slide.
8. **Structure.** Does the opening state why the audience should care in the first minute? Is the main message said clearly at least twice? Does the close end with a clear ask or takeaway, not "that's it, questions?"
9. **Prioritize** to three changes that save the most time or add the most clarity.

## Checks / Common mistakes
- Do not overcount fillers that are part of meaning ("so" as a real connector).
- Do not judge accent or voice; focus on clarity, pace and structure.
- Verify timestamps by listening to a few flagged spots.
- Keep the transcript and recording local; delete working files if the user asks.

## Output
1. Summary: total time vs limit, overall pace, filler rate, the three top changes.
2. Per-slide table: Slide, Start, Duration, Budget, Over/Under, WPM, Fillers, Note.
3. Timestamped list of moments to rework, with suggested rewrites.
4. A trimmed outline if the talk is over time.
