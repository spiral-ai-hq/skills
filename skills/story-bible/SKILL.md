---
name: story-bible
description: Builds and maintains a story bible for a novel, series, screenplay or game script, tracking characters, names and spellings, ages and relationships, places, world rules, objects, a dated timeline and per-chapter summaries, then runs continuity checks against the manuscript and reports contradictions with chapter references. Use when a user asks to create a series bible or character sheet, track a timeline across chapters, check a manuscript for continuity errors, keep names and details consistent, or prepare notes for a sequel.
---

# Story Bible

Keeps every fact in a long manuscript in one place and checks the text against it.

## When to use

- Novels, series, long-form fiction, scripts and game narratives with many characters or a complex timeline.
- Before revision or handing to an editor, to catch continuity errors.
- Starting a sequel from an existing book.

## When not to use

- Writing or rewriting the story itself unless asked; this skill records and checks.

## Before you start

- Get the manuscript (chapter files or one document) and any notes the author already keeps.
- Ask what the author treats as canon when the text and their notes disagree.
- Ask for the preferred format: a Markdown file per section, or a spreadsheet with tabs.
- Unpublished manuscripts are confidential. Work locally and do not paste text into third-party tools or services without the author's say.

## Structure

Use stable IDs so entries can be cross-referenced.

1. **Characters:** ID, full name and spelling, nicknames and who uses them, age or birth date, physical details (eyes, hair, height, scars), family and relationships, job, voice notes (speech habits), first appearance (chapter), arc notes, status (alive, missing, dead as of chapter N).
2. **Places:** name, description, geography and travel times between places, who lives there.
3. **Timeline:** one row per event: story date or day count, time of day, chapter and scene, event, characters present. Include backstory events with dates.
4. **World rules:** magic, technology, laws, politics, currency, calendars. State limits and costs.
5. **Objects:** important items, who holds them, where they are by chapter.
6. **Glossary:** invented words, spellings, capitalization.
7. **Chapter summaries:** two to five lines each, with POV, story date and new facts introduced.
8. **Open threads:** setups, promises and mysteries, with where they are paid off (or not yet).

## Workflow

1. **Extract chapter by chapter.** For each chapter, record new facts with a chapter and page or line reference. Quote the short phrase that states the fact so it can be found later.
2. **Merge into the bible.** When a fact repeats, add the new reference. When it conflicts, log a continuity flag instead of choosing.
3. **Build the timeline.** Convert relative times ("three days later", "that winter") to a day count or calendar. Check ages against birth dates, travel times against distances, moon phases or seasons if mentioned.
4. **Run the continuity check:**
   - Name spellings and nicknames.
   - Physical details and injuries over time.
   - Who knows what, and when they learned it.
   - Object locations and possession.
   - Dead or absent characters appearing.
   - Day of week, weather and season consistency.
   - World-rule violations.
   - Open threads never resolved.
5. **Report flags** in a table:

   | # | Type | Fact A (chapter, quote) | Fact B (chapter, quote) | Suggested fix | Severity |
   |---|---|---|---|---|---|

   Let the author decide the fix. Suggest the smallest change.
6. **Keep it current.** After each revision, update entries for changed chapters and rerun the check for affected facts.

## Checks / Common mistakes

- Recording the author's notes as canon when the text says otherwise. Flag the difference.
- Missing implied facts (a character "who had never seen the sea" later remembering a beach trip).
- Names that look too similar (Mara and Maura) can confuse readers; note them as a style flag.
- Search for every spelling variant, not just the main one.
- Characters' ages drifting across a multi-year timeline.

## Output

The story bible files or spreadsheet, the continuity flag table with references, and a short summary: counts of flags by type and the highest-severity issues first.
