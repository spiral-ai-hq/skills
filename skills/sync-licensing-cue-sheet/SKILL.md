---
name: sync-licensing-cue-sheet
description: "Prepares sync licensing paperwork for a pitch or placement: checks writer and publisher splits and master ownership total 100%, builds a music cue sheet with usage types and timings, drafts library/supervisor metadata as CSV and lists open clearance questions, without ever claiming rights are cleared. Use when the user says \"cue sheet\", \"sync pitch\", \"music supervisor wants metadata\", \"one-stop\", \"splits sheet\", \"placement paperwork\" or \"PRO registration for my sync\"."
---

# Sync licensing and cue sheet

Use this for a track being pitched to a music supervisor or library, or a placement that needs a cue sheet filed with performing rights organisations (PROs).

**Say once:** "This prepares paperwork; it does not clear rights or give legal advice. Licences are agreed in writing by the rights holders; check contracts with a music lawyer where money or exclusivity is involved."

## Inputs to ask for

Per track:

1. Title (and alternate titles/versions: instrumental, clean, stems, cutdowns).
2. Writers (composers and lyricists): legal name, PRO (ASCAP, BMI, SESAC, GMR, SOCAN, PRS for Music, GEMA, SACEM, APRA AMCOS, JASRAC…), IPI/CAE name number, share of the composition.
3. Publishers: name, PRO, IPI, share, and administrator if any.
4. Master owner(s) and shares; label; ISRC (ISO 3901, 12 characters: `CC-XXX-YY-NNNNN`, written without hyphens in metadata).
5. ISWC (ISO 15707, `T-123.456.789-C`) if the work is registered.
6. Samples, interpolations, featured artists, session players with any contractual restrictions.

For a placement, also: production title, episode/number, production company, air date or release, territory, media, and the edit with timings.

## Steps

1. **Build the splits table** per track, publishing and master separately.
   - Composition: writer shares must total 100%. Publisher shares follow the deals (common convention splits each writer's share 50/50 between writer and publisher shares, but the user's contracts decide; never assume).
   - Master: owner shares must total 100%.
   - Flag: totals ≠ 100.00%, a writer without PRO or IPI, a publisher share with no publisher named (unpublished writers often self-publish or leave it to the PRO), names spelled differently across rows.
2. **Check one-stop status.** A track is one-stop only if the sender controls (or administers with written authority) 100% of both the master and the publishing. List each party whose approval is still needed. If any share is unknown, it is not one-stop.
3. **Check samples.** Every sample or interpolation needs both a master-use clearance (for a recorded sample) and a publishing clearance from its owners. List each with what is cleared, in writing or not.
4. **Draft the metadata** for supervisors and libraries:
   - One-line description (≤ 120 characters, what it sounds like and what scene it fits).
   - Genre, sub-genre, 3–6 moods, tempo (BPM, measured, not guessed: from the DAW session or a tempo analysis tool), key, time signature, instruments, vocal (male/female/none, language), explicit (Y/N), versions available, era/sound-alikes only as "for fans of".
   - Embed the same in the audio files where possible: ID3 tags for MP3 (title, artist, composer, publisher, ISRC in `TSRC`, comment), and BWF/iXML or RIFF INFO for WAV. A tag editor (Kid3, Mp3tag) can write all of these including ISRC; on the command line, `ffmpeg -i in.mp3 -metadata title="…" -metadata composer="…" -metadata publisher="…" -codec copy out.mp3` writes the basic ID3 frames. Check the result with `ffprobe out.mp3` before sending.
5. **Build the cue sheet** for a placement. Use the production's in and out timings from the final edit, in `HH:MM:SS:FF` or `MM:SS`. Usage codes (the common North American set, which most PRO cue sheet tools use): BI background instrumental, BV background vocal, VI visual instrumental, VV visual vocal, MT main title, ET end title, OT/OO open/close theme, LO logo. Ask the production's music supervisor which codes their cue sheet service uses.
   - Each use is a separate line, even of the same track. Duration = out − in.
   - Writers and publishers listed with role (C composer, A author/lyricist, CA composer/author, E publisher), PRO and share.
6. **Validate.** Every cue: duration > 0, sums of shares per cue = 100%, every writer has a PRO or is marked "not affiliated", titles match the PRO registrations exactly.
7. **List open clearance questions** in plain language for the user to resolve before the licence is signed.

## Output format

Splits check:

| Track | Party | Role | PRO | IPI | Publishing % | Master % | Issue |
|---|---|---|---|---|---|---|---|

Cue sheet:

| Cue # | Title | Usage | In | Out | Duration | Composer(s) (PRO, %) | Publisher(s) (PRO, %) | Master owner |
|---|---|---|---|---|---|---|---|---|
| 1 | Night Drive | BI | 00:12:04 | 00:13:01 | 0:57 | Jane Roe (BMI, 50%), Li Wei (PRS, 50%) | Roe Songs (BMI, 50%), self (PRS, 50%) | Roe Records 100% |

Metadata CSV (UTF-8, one row per track/version), header:

```
title,version,isrc,iswc,writers,publishers,master_owner,one_stop,genre,moods,bpm,key,time_signature,instruments,vocal,explicit,description
```

Open clearance questions, e.g.:

```
1. Night Drive: publisher for Li Wei's 50% not named — self-published or administered?
2. Night Drive: 2-second vocal sample at 1:12 — source and clearance status unknown.
3. Not one-stop: master co-owner (Studio X, 20%) has not approved sync use.
```

## Rules

- Never state that a track is cleared, pre-cleared or one-stop unless the user confirms written authority from every rights holder.
- Never invent IPI, ISRC or ISWC numbers; leave blank and list as missing.
- Do not give fee advice.
