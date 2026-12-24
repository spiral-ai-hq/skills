---
name: fcpxml-editing
description: Reads, generates and batch-edits Final Cut Pro XML (FCPXML and fcpxmld bundles), including resources, formats and assets, the project spine, asset-clips, gaps, connected clips and lanes, markers and chapter markers, audio and video roles, and rational time values. Use when a user asks to parse an exported Final Cut Pro timeline, add markers from a list or transcript, rename or re-role clips in bulk, build a rough cut from a spreadsheet or EDL-like data, or convert timeline data to or from FCPXML with Python.
---

# FCPXML Editing

Reads and writes Final Cut Pro timelines as XML so edits that are slow by hand (markers, roles, rough cuts) can be scripted.

## When to use

- Bulk changes: add hundreds of markers, set roles on every clip, rename clips.
- Building a timeline from data: selects lists, transcripts, shot logs.
- Extracting data: clip lists, durations, marker reports.

## When not to use

- Color, effects parameters or complex titles: edit those in the app.
- Premiere or Resolve XML (xmeml) or EDL: different formats, though Resolve can import FCPXML.

## Before you start

- Get an export from the user's own Final Cut Pro (File > Export XML) of a small sample project. Read its `version` attribute on the root `fcpxml` element and match it when writing. Newer Final Cut Pro versions export a `.fcpxmld` bundle; the XML is the `Info.fcpxml` file inside.
- Element and attribute details change between versions. Check Apple's FCPXML reference for that version, and validate against the DTD for that version, which ships inside the Final Cut Pro app bundle.
- Media paths in the XML must point to files on the user's machine.

## Structure

```xml
<fcpxml version="1.10">
  <resources>
    <format id="r1" name="FFVideoFormat1080p2398" frameDuration="1001/24000s" width="1920" height="1080"/>
    <asset id="r2" name="A001_C002" start="0s" duration="48048/24000s" hasVideo="1" hasAudio="1" format="r1">
      <media-rep kind="original-media" src="file:///Volumes/Media/A001_C002.mov"/>
    </asset>
  </resources>
  <library>
    <event name="Selects">
      <project name="Rough Cut">
        <sequence format="r1" tcStart="0s" tcFormat="NDF" duration="24024/24000s">
          <spine>
            <asset-clip ref="r2" name="A001_C002" offset="0s" start="12012/24000s" duration="24024/24000s" audioRole="dialogue">
              <marker start="18018/24000s" duration="1001/24000s" value="Check focus"/>
            </asset-clip>
          </spine>
        </sequence>
      </project>
    </event>
  </library>
</fcpxml>
```

Older versions put the media path in a `src` attribute on `asset` instead of a `media-rep` child; copy whatever the user's export does.

## Time values

- Times are rational seconds: a fraction followed by `s`, such as `"1001/24000s"`, or whole seconds such as `"5s"`.
- `offset`: where the clip sits in its parent's timeline. `start`: the in point inside the source media. `duration`: length.
- Every time must land on a frame boundary of the sequence's `frameDuration`. Compute in integer frames, then convert: frames times 1001, over 24000, for 23.976.
- Marker `start` values are in the clip's source time, not the timeline's.
- Use Python's `fractions.Fraction` to avoid float rounding.

## Workflow

1. Parse with `xml.etree.ElementTree` or `lxml`. Index `resources` by `id`.
2. Walk the `spine` in order. Primary storyline items: `asset-clip`, `clip`, `ref-clip`, `sync-clip`, `gap`, `title`, `transition`. Connected items are children of a storyline item with a `lane` attribute (positive above, negative below).
3. For edits:
   - **Markers:** add `marker` (with `completed="0"` or `"1"` for to-do markers) or `chapter-marker` children to the clip that spans the time.
   - **Roles:** set `audioRole` and `videoRole` attributes; subroles look like `dialogue.dialogue-1`. Custom roles must also exist in the library or be accepted on import.
   - **Rough cut:** append `asset-clip` elements with consecutive `offset` values; update the sequence `duration`.
4. Keep resource `id` values unique; new resources get new ids.
5. Write with an XML declaration and a `<!DOCTYPE fcpxml>` line, as exports do.
6. Validate: `xmllint --noout --dtdvalid FCPXMLv1_10.dtd out.fcpxml`, using the DTD that matches the version.
7. Import into a new event first (File > Import > XML) and check the result before replacing anything.

## Checks / Common mistakes

- Times off frame boundaries cause import errors or silent rounding.
- Confusing `offset` and `start` puts clips in the wrong place or wrong in point.
- Mismatched `format` frame rates between asset and sequence.
- Missing media shows as offline; check paths and URL-encode spaces as `%20`.
- Editing the only copy of a project: always work on exports and new imports.

## Output

The script or the edited `.fcpxml`, a summary of changes (counts of clips, markers, roles changed), validation output, and import steps.
