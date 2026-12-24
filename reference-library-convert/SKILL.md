---
name: reference-library-convert
description: Moves citation libraries between EndNote, Mendeley, Zotero and BibTeX, BibLaTeX or CSL JSON files, using RIS, EndNote XML and BibTeX exports and pandoc conversions, then cleans duplicates, broken fields, encoding problems and missing DOIs. Use when the user wants to switch reference managers, export a library for LaTeX or pandoc, convert a .bib, .ris, .enl or .xml file, fix a messy bibliography, merge duplicate references, or keep attachments and notes during a migration.
---

# Reference library conversion

Move a citation library from one tool or format to another without losing fields, then clean it.

## When to use

- Switching between EndNote, Mendeley and Zotero.
- Producing a .bib for LaTeX or a CSL JSON file for pandoc or other tools.
- Cleaning duplicates, broken author names, bad encoding and missing identifiers.

## When not to use

- Formatting a bibliography to a style by hand. Pick a CSL or BibTeX style instead.

## Before you start

- Ask for the source and target tools and their versions, the library size, and whether PDFs, notes, tags and groups must move too.
- Ask the user to make a full backup of the source library first (EndNote: File > Save a Copy, or a compressed library; Zotero: copy the data directory).
- Keep the library on the user's machine. Do not upload it to online converters; it may hold unpublished work or personal notes.
- Menu paths change between versions. Check the vendor's current help page (Zotero documentation, EndNote help, Mendeley Reference Manager guides) when a menu does not match.

## Workflow

1. Pick the route that keeps the most data:
   - EndNote to Zotero: export as EndNote XML (File > Export, type XML) and import into Zotero (File > Import). XML keeps more fields than RIS. Move PDFs by keeping file links, or re-attach afterward.
   - Mendeley to Zotero: use Zotero's built in Mendeley Reference Manager import (File > Import), which signs in to the Mendeley account and brings collections and files. Fall back to a BibTeX or RIS export.
   - Zotero to EndNote: export RIS from Zotero, import in EndNote with the RIS filter.
   - Any manager to LaTeX: in Zotero, use the Better BibTeX plugin for stable citation keys and an auto updating export. Otherwise export BibTeX or BibLaTeX directly.
   - Between files: pandoc converts bibliographies, for example `pandoc refs.bib -s -f biblatex -t csljson -o refs.json` and `pandoc refs.json -s -f csljson -t biblatex -o refs.bib`. Check `pandoc --list-input-formats` for the user's version.
2. Import into a fresh, empty library or a new collection, so you can compare counts with the source.
3. Compare: item counts by type, a random sample of 20 items field by field, and items with attachments.
4. Clean duplicates. In Zotero, use the Duplicate Items view and merge, choosing the master item with the best metadata. In EndNote, use Library > Find Duplicates. Review each pair; different editions or preprints are not duplicates.
5. Fix fields, common problems first:
   - Authors: one person per entry, "Last, First" in BibTeX, joined with `and`. Corporate authors in double braces: `{{World Health Organization}}`.
   - Titles: protect proper nouns and acronyms from lowercasing in BibTeX with braces: `title = {The {COVID-19} response in {Brazil}}`.
   - Page ranges with `--` in BibTeX; plain hyphen elsewhere.
   - Encoding: save as UTF-8. Replace mojibake (such as "Ã©" for "é") at the source.
   - DOIs: store the bare DOI (`10.xxxx/...`), not a full URL. Use the manager's "retrieve metadata" or a DOI lookup to fill gaps, then spot check.
   - Item types: theses, reports and chapters often import as journal articles. Fix the type, then the type specific fields.
6. Citation keys: decide one pattern (for example author, year, first word of title) and keep keys stable once a manuscript cites them. Changing keys breaks existing documents.
7. Re-link documents. Word documents with live EndNote or Zotero fields cannot be switched directly. Zotero can convert EndNote or Mendeley citations only in some cases; check the Zotero documentation on "Transferring citations" before promising it, and keep a copy of the document.

## Checks / Common mistakes

- Counts before and after match, or every difference is explained.
- Attachments open from the new library.
- Notes and tags came across, or the user knows they did not.
- The .bib compiles: run the document with `biber` or `bibtex` and read the warnings.
- No duplicate citation keys in the .bib.
- Do not run bulk "retrieve metadata" without review; it can overwrite correct data.

## Output

- The new library or file, the route used, and before and after counts.
- A list of items needing manual review (failed imports, unresolved duplicates, missing fields).
