---
name: qualitative-coding
description: Codes interview and focus group transcripts the way qualitative researchers do in NVivo, ATLAS.ti, MAXQDA or Dovetail, by building a codebook, running open and focused coding passes, checking agreement between coders, grouping codes into themes and pulling supporting quotes. Use when a user asks to code transcripts, do thematic analysis, build a codebook, find themes in user interviews, tag research notes, or prepare a coded export for NVivo.
---

# Qualitative Coding

Turn transcripts into a traceable codebook, coded segments, themes and quotes.

## When to use
- User research or academic interviews, focus groups, open-ended survey answers.
- Building or applying a codebook, or reviewing someone else's coding.

## When not to use
- Large-scale sentiment or topic counting where a quantitative text method fits better.
- Clinical or legal judgments about participants.

## Before you start
1. Research questions and the analysis approach: inductive (codes from the data), deductive (codes from a framework), or both. If they name one, follow it (for example reflexive thematic analysis after Braun and Clarke, or framework analysis).
2. The transcripts: format (DOCX, TXT, VTT, CSV), number, speaker labels, and whether they are de-identified.
3. An existing codebook, if any.
4. Whether results must import into a tool (NVivo, ATLAS.ti, MAXQDA, Dovetail) and in what format.
5. Consent and ethics: what participants agreed to. Transcripts are personal data. Keep them local. Do not paste them into third-party tools. Replace names, employers and places with placeholders (P01, [company]) before analysis if not already done.

## Workflow
1. Familiarize. Read each transcript once. Write a short memo per participant: context, key moments, surprises.
2. First pass, open coding. Code meaningful segments (a sentence to a short paragraph) with short descriptive labels. Stay close to the participant's words. Record for each segment: transcript ID, line or timestamp, speaker, segment text, code.
3. Build the codebook from the first two or three transcripts:

   | Field | Content |
   |---|---|
   | Code | short name |
   | Definition | what it means |
   | Include when | rule |
   | Exclude when | rule, and which code to use instead |
   | Example | one real quote with its ID |
   | Parent | higher-level category, if any |

4. Second pass, focused coding. Apply the codebook to all transcripts. Merge near-duplicates, split overloaded codes, and log every codebook change with a date and reason.
5. Agreement check, when there are two or more coders or the user wants one. Double-code a sample (for example 10 to 20 percent of segments), compare, discuss disagreements and refine definitions. Report percent agreement or Cohen's kappa if requested, and note that some approaches (such as reflexive thematic analysis) do not use agreement scores.
6. Themes. Group codes into candidate themes that answer the research questions. For each theme write: name, one-paragraph description, codes included, how many participants it appears in, and counter-examples. A theme is a pattern of shared meaning, not just a frequent code.
7. Quotes. Pick two to four quotes per theme from different participants. Keep the ID. Trim with ellipses, but never change meaning.
8. Export. CSV of coded segments (ID, location, code, text), the codebook, and theme summaries. For NVivo, codes can be created as a hierarchy and cases as participants with attributes; check NVivo's current import options for codebooks and datasets before promising a file format.

## Working with NVivo users
- NVivo calls the unit of coding a code (older versions said node). Codes can nest under parent codes.
- Participants are usually set up as cases with attributes (role, segment, region) so matrix coding queries can compare groups.
- If the team codes in NVivo directly, hand back the codebook with definitions and examples, so they can create the code hierarchy and apply it in the tool.
- Memos in NVivo can be linked to files and codes. Keep your analytic memos in a form the team can paste in.

## Checks / Common mistakes
- Every theme traces back to coded segments, and every quote to a transcript and location.
- Counting mentions is not the same as importance. Report participant counts, not raw code frequency, if you report numbers at all.
- Do not let early codes force later data. Re-read early transcripts after the codebook stabilizes.
- Watch for interviewer words being coded as participant views.
- Do not identify participants through combinations of details in quotes.
- State your own role: AI-assisted coding should be reviewed by the researcher, who owns the interpretation.

## Output
- Codebook (table), with change log.
- Coded segments file.
- Theme summary with participant counts, counter-examples and quotes.
- Memo on method: passes done, agreement check, limits and open questions.
