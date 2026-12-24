---
name: ear-training-drills
description: Runs graded ear-training drills for intervals, chord qualities, chord progressions and melodic dictation, generating each prompt as MIDI and rendering it to audio with a local synth (FluidSynth), widening the answer set as accuracy passes 80% and repeating missed items. Use when the user says "ear training", "interval quiz", "train my ear", "chord quality drills", "hear ii-V-I", "melodic dictation practice" or "aural skills exam practice".
---

# Ear-training drills

Use this when a musician wants to practise recognising intervals, chords, progressions or melodies by ear, with audio they can play.

## Inputs to ask for

1. Level: beginner, intermediate, advanced (or the exam they study for, e.g. ABRSM aural tests, a conservatory entrance test).
2. Goal: intervals (ascending, descending, harmonic), chord qualities (triads, sevenths), progressions (functional harmony in major/minor), melodic dictation.
3. Whether they can run commands locally (Python 3 and FluidSynth). If not, use the no-tools mode below.

## Setup (local audio)

- Python package: `pip install mido`.
- Synth and a General MIDI SoundFont: Debian/Ubuntu `sudo apt install fluidsynth fluid-soundfont-gm` (SoundFont at `/usr/share/sounds/sf2/FluidR3_GM.sf2`); macOS `brew install fluid-synth` plus any GM `.sf2` file the user downloads.
- Render: `fluidsynth -ni -F q01.wav -r 44100 /usr/share/sounds/sf2/FluidR3_GM.sf2 q01.mid` (the `-F` output file and options come before the SoundFont and MIDI file).

Write MIDI with mido: one track, tempo 80 BPM, piano (program 0); melodic interval = two notes of one beat each; harmonic interval or chord = notes together for two beats. Keep the answer key in a separate file the learner does not open (`answers.json`), and name audio files only by number.

## Item sets and progression

Start small and grow. Begin with the first row for the goal; add the next items when the current set reaches **≥ 80% over the last 20 answers** and every item in it ≥ 70%.

| Goal | Start set | Add next, in order |
|---|---|---|
| Intervals | P4, P5, P8 | M3, m3 → M2, m2 → M6, m6 → m7, M7 → tritone; then descending, then harmonic |
| Chord qualities | major, minor triad | diminished, augmented → inversions → dom7, maj7, min7 → m7♭5, dim7 |
| Progressions (major) | I–IV–V–I, I–V–vi–IV | ii–V–I → I–vi–ii–V → secondary dominant V/V → minor key i–iv–V–i |
| Melodic dictation | 3 notes, stepwise, do–re–mi–fa–sol | wider range → leaps within the tonic triad → 2 bars with rhythm → chromatic neighbour notes |

Randomise every prompt: root note (MIDI 48–72 for intervals and chords, so the sound stays in a comfortable register), direction where relevant, and the order of items. For progressions and dictation, play the tonic chord first (a cadence I–IV–V–I) to set the key, then the item.

## Drill loop

1. Generate a set of 10 prompts weighted toward items due for review (see tracking).
2. Learner plays a file and answers. Accept the interval/chord name or a number.
3. Give immediate feedback: correct/incorrect, the right answer, and a reference.
   - Interval reference tunes (ascending; offer one the learner knows, or let them choose their own): m2 *Jaws* theme; M2 *Happy Birthday*; m3 *Greensleeves*; M3 *When the Saints Go Marching In*; P4 *Here Comes the Bride*; tritone *The Simpsons* theme; P5 *Twinkle Twinkle Little Star*; m6 *The Entertainer* (opening leap); M6 *My Bonnie Lies Over the Ocean*; m7 *Somewhere* (West Side Story); M7 *Take On Me* (chorus leap); P8 *Somewhere Over the Rainbow*.
   - Chords: describe the sound and the distinguishing interval (minor vs major: the third; diminished: both thirds minor; dominant 7th vs major 7th: the top note a whole step vs a half step below the octave).
   - Offer a replay of the correct answer next to the learner's wrong answer for comparison (render both).
4. After the set, update tracking and say whether a new item unlocks.

## Tracking and repetition

Keep `progress.csv` with columns: `date,item,correct,attempts`. Per item compute accuracy over its last 10 attempts. Selection weight for the next set: items under 70% appear about three times as often as items over 90%; an item missed in this set appears at least twice in the next one. An item is "mastered" after 3 sessions in a row at ≥ 90%.

## No-tools mode

If the learner cannot run commands, give each prompt as notes to play on any keyboard or a free online piano, played by someone else or with eyes closed after a random shuffle: e.g. "Q3: play G3 then C4" (answer key held back until they answer). For singing practice, give the starting note and ask them to sing the interval, then check with the instrument.

## Session report

```
Session 6 — Intervals (ascending)            Set: P4 P5 P8 M3 m3 M2 m2
Score: 17/20 (85%)   Last 20 overall: 82% → unlocks M6 and m6 next session
Per item: P4 100% · P5 90% · P8 100% · M3 80% · m3 60% · M2 90% · m2 75%
Mastered: P4, P8
To review: m3 (confused with M3 twice), m2
Next set adds: M6, m6 (reference: My Bonnie / The Entertainer)
```

Never report accuracy you did not compute from the answers given in the session.
