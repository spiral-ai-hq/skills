---
name: accessible-pdf
description: Makes PDFs usable with screen readers and checks them against PDF/UA (ISO 14289) and WCAG - fixes the source document first, exports tagged PDF, then checks tags and structure, reading order, alternative text for figures, table headers, document language, title and bookmarks with veraPDF, PAC or Acrobat's accessibility checker plus a manual screen reader pass. Use when the user asks for an accessible PDF, tagged PDF, PDF/UA, Section 508 or WCAG compliance for a PDF, alt text in a PDF, or to fix PDF reading order.
---

# Accessible PDF (Tagged PDF and PDF/UA)

Produce PDFs that screen reader users can read in the right order with real headings, lists, tables and image descriptions, and verify it.

## When to use

- Exporting reports, forms or handouts that must be accessible.
- Remediating an existing PDF that fails an accessibility check.
- Preparing evidence for a PDF/UA or WCAG conformance claim.

## When not to use

- A web page would serve the reader better: accessible HTML is usually easier to get right than a PDF.
- Formal conformance statements for legal or procurement purposes: the final claim needs review by a qualified accessibility specialist. Automated checkers cannot prove conformance.

## Before you start

- Get the source file (Word, InDesign, PowerPoint, LaTeX, HTML). Fixing the source and re-exporting beats patching the PDF.
- Ask which standard applies: PDF/UA-1 (ISO 14289-1), WCAG 2.x level AA, or a local rule (for example Section 508 in the US or EN 301 549 in the EU).
- Tools available: Adobe Acrobat Pro (tags panel, reading order, accessibility checker), PAC (free PDF Accessibility Checker for Windows), veraPDF (open source, validates PDF/UA machine-checkable rules), and a screen reader (NVDA on Windows, VoiceOver on macOS).
- Do not upload confidential PDFs to online checkers.

## Workflow

1. **Fix the source.**
   - Use real heading styles (Heading 1, 2, 3) in order; do not fake headings with bold text.
   - Use real list formatting and real tables with a marked header row; avoid merged cells and tables used for layout.
   - Add alt text to every meaningful image; mark decorative images as decorative.
   - Set the document title and language in the file properties.
   - Links with meaningful text ("Annual report 2025", not "click here").
   - Enough color contrast; do not rely on color alone.
2. **Export tagged PDF.**
   - Word: Save as PDF with the option for document structure tags for accessibility turned on (wording varies by version).
   - InDesign: export with "Create Tagged PDF" and set the export tags and article order.
   - LaTeX: tagging support is in active development; check the current LaTeX tagging project status and use a recent TeX distribution.
3. **Run an automated check.**
   ```bash
   verapdf --flavour ua1 --format text report.pdf
   ```
   Check `verapdf --help` for the flag names in your version. Also run PAC (it reports PDF/UA and WCAG machine checks and shows a structure preview) or Acrobat's Full Check.
4. **Fix what the checker reports.** Common fixes in Acrobat Pro:
   - Missing tags: use the automatic tagging only as a starting point, then correct.
   - Wrong tag types: change a `P` that is a heading to `H1`/`H2`, lists to `L`/`LI`/`LBody`, tables to `Table`/`TR`/`TH`/`TD` with header scope.
   - Figures: `Figure` tags need `Alt` text; decorative content becomes an artifact.
   - Document: set the language (`/Lang`), title, and "display document title" in initial view.
   - Headers, footers and page numbers: mark as artifacts so they are not read on every page.
5. **Check the reading order** in the tags tree and the Order panel; it must follow the visual reading order, including multi-column layouts and sidebars.
6. **Test with a screen reader.** Read the whole document with NVDA or VoiceOver: headings list, links list, tables cell by cell (headers announced), images (alt text read), form fields (labels read, tab order logical).
7. **Forms:** every field needs a tooltip (accessible name), a logical tab order, and clear error instructions.

## Checks / Common mistakes

- "Passed the automated check" is not "accessible". Some PDF/UA requirements (alt text quality, logical reading order, correct heading levels) need human judgment.
- Scanned PDFs have no text. Run OCR first, then tag; check OCR accuracy.
- Alt text that repeats the caption or says "image of". Describe the purpose; for charts, give the key takeaway and put the data in a table.
- Headings that skip levels or start at H3.
- Re-exporting from the source after hand fixes in Acrobat wipes those fixes. Fix the source when you can.
- Fonts not embedded or missing Unicode mapping makes text unreadable to assistive technology.

## Output

The accessible PDF, the checker reports (veraPDF or PAC) before and after, a list of manual checks done with a screen reader and their results, and any remaining issues that need a specialist's review.
