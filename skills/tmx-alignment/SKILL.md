---
name: tmx-alignment
description: Aligns old source and target documents segment by segment and writes a clean, deduplicated TMX 1.4b translation memory, with a review table for every doubtful pair. Use when the user says "align these translations", "build a TM from old files", "make a TMX from source and target documents", "legacy translation alignment" or wants to import past translations into a TMS or CAT tool.
---

# TMX alignment

Use this when the user has documents in one language and their existing translations, and wants a translation memory (TMX) built from them.

## Inputs to ask for

Ask once, in one message, for anything missing:

1. The source files and the matching target files (which file pairs with which).
2. The language pair as BCP 47 tags (IETF BCP 47, e.g. `en-US`, `de-DE`, `pt-BR`, `zh-Hans`).
3. The tool the TMX is for (Trados, memoQ, Phrase, XTM, Smartcat, OmegaT…), so you know whether it wants region subtags and how it treats inline tags.
4. Whether the target files may be newer revisions than the source (then expect inserted or deleted sentences).

## Steps

1. **Extract text with structure.** Convert each file to plain text, keeping one block per heading, paragraph, list item and table cell.
   - DOCX, ODT, HTML, Markdown: `pandoc input.docx -t plain --wrap=none -o input.txt` (keeps paragraphs as blank-line separated blocks).
   - PDF: `pdftotext -layout input.pdf input.txt` (poppler-utils); check for broken hyphenation and running headers/footers and remove them.
   - XLIFF or bilingual files already contain pairs: read `<source>`/`<target>` directly and skip alignment.
   - Record the block type (heading, list, cell, body) next to each block; you will align on it in step 3.
2. **Segment both sides with the same rules.** Split blocks into sentences using one rule set per language (SRX, Segmentation Rules eXchange, if the user's TMS exports one; otherwise these rules):
   - Break after `.`, `?`, `!`, `。`, `？`, `！` followed by space or end of block.
   - Do not break after abbreviations (`e.g.`, `i.e.`, `Dr.`, `Nr.`, `z. B.`, `S.`, `p.`), initials, ordinal numbers in German (`3. Mai`), decimals (`3.5`, `3,5`) or version numbers (`v2.1.0`).
   - Keep numbers, URLs, e-mail addresses and placeholders (`{0}`, `%s`, `{{name}}`, `<b>`) whole.
3. **Align by structure first.** Pair headings with headings, list items with list items and table cells with cells in order. Only when block counts match within a section do you align sentences inside those blocks.
4. **Then align by evidence.** For the remaining sentences, score each candidate pair:
   - Length ratio (characters) close to the language pair's typical ratio; compute the median ratio over the structurally aligned pairs and treat ratios outside 0.5x–2x of that median as suspicious.
   - Shared anchors: numbers, dates, product names, URLs, codes and tags that must appear on both sides.
   - Order: alignments do not cross.
   - If `hunalign` is installed, run it on the segmented files (one sentence per line): `hunalign -utf -realign null.dic source.txt target.txt > aligned.txt` (an empty `null.dic` works when you have no bilingual dictionary). Its third column is a confidence score; send pairs below 0.3 to review.
5. **Do not force pairs.** Every 1:2, 2:1, 1:0 and 0:1 alignment goes into the review table, not the TMX, unless the user approves merging (a 1:2 may become one TU whose target is two sentences).
6. **Check inline tags and placeholders.** For each pair, the multiset of placeholders, numbers and tags in the source must equal the target's. A mismatch goes to review with the difference shown.
7. **Clean.**
   - Drop exact duplicates (same source and same target).
   - Same source with different targets: keep the newest (by file date or the user's say) and list the others in the report.
   - Drop segments that are only numbers, punctuation, tags or a single URL, and pairs where target equals source (untranslated), unless the user wants them.
   - Trim leading and trailing whitespace; normalize non-breaking spaces only if the target language does not need them (French uses them before `: ; ! ?`).
8. **Write TMX 1.4b** (LISA TMX 1.4b, the version every major TMS imports). Escape `&`, `<`, `>` in text. Represent inline tags with `<ph>`, `<bpt>`/`<ept>` (paired, with matching `i`), or `<it>`. Save as UTF-8.
9. **Validate.** The file must be well-formed XML: `xmllint --noout memory.tmx`. Count `<tu>` elements and compare with "pairs kept". If the TMS rejects it, the usual causes are a wrong `srclang` (must match the `xml:lang` of the source `<tuv>` exactly), a missing required header attribute, or unpaired `<bpt>`/`<ept>`.

## TMX template

```xml
<?xml version="1.0" encoding="UTF-8"?>
<tmx version="1.4">
  <header creationtool="Claude tmx-alignment" creationtoolversion="1.0"
          segtype="sentence" o-tmf="plaintext" adminlang="en-US"
          srclang="en-US" datatype="plaintext"
          creationdate="20261224T120000Z"/>
  <body>
    <tu creationdate="20261224T120000Z">
      <prop type="x-source-file">manual_v3.docx</prop>
      <tuv xml:lang="en-US"><seg>Press <ph x="1">&lt;b&gt;</ph>Start<ph x="2">&lt;/b&gt;</ph> to begin.</seg></tuv>
      <tuv xml:lang="de-DE"><seg>Drücken Sie <ph x="1">&lt;b&gt;</ph>Start<ph x="2">&lt;/b&gt;</ph>, um zu beginnen.</seg></tuv>
    </tu>
  </body>
</tmx>
```

Required header attributes in TMX 1.4b: `creationtool`, `creationtoolversion`, `segtype`, `o-tmf`, `adminlang`, `srclang`, `datatype`. Dates use the `YYYYMMDDThhmmssZ` format.

## Output format

1. `memory.tmx` (the clean TM).
2. `alignment-review.csv` (UTF-8 with BOM so Excel opens it correctly) with columns:

| # | Type (1:2, 2:1, 1:0, 0:1, tag mismatch, low score) | Source segment(s) | Target segment(s) | Problem | Suggested action |
|---|---|---|---|---|---|

3. A summary in the reply:

```
Language pair: en-US → de-DE    Files: 4 pairs
Segments extracted: source 1,240 / target 1,228
Pairs kept in TMX: 1,105
Flagged for review: 87 (1:2: 21, 2:1: 14, unmatched: 30, tag mismatch: 9, low score: 13)
Dropped: 48 (exact duplicates: 31, numbers/tags only: 12, untranslated: 5)
Near-duplicate sources, newest kept: 6 (listed in review CSV)
xmllint: well-formed
```

Never report a pair count you did not count from the file you wrote.
