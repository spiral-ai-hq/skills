---
name: thesis-template
description: Sets up a thesis or dissertation file to a university's formatting rules in LaTeX or Microsoft Word, covering margins, line spacing, front matter order, roman and arabic page numbering, headings, table of contents, lists of figures and tables, captions, bibliography and PDF/A output, and runs the graduate school's format checklist before submission. Use when a student asks for a thesis template, a LaTeX class or preamble for their university, fixing page numbers or section breaks in Word, or checking a dissertation against format review requirements.
---

# Thesis template

Build a thesis file that passes the graduate school's format review on the first try.

## When to use

- Starting a thesis in LaTeX or Word to a school's rules.
- Fixing numbering, spacing, table of contents or caption problems in an existing file.
- A final format check before submission.

## When not to use

- Writing or revising the content. That is a separate writing task.

## Before you start

- Get the school's current formatting guide (graduate school or library page) and any official template. If the school provides a LaTeX class or Word template, use it rather than building one. Rules change; do not rely on memory of a school's rules.
- Ask for: degree, department, citation style, whether the PDF goes to a repository (many require PDF/A), and any embargo or copyright page wording.
- Write the rules down as a checklist before you touch the file.

## Workflow

### Checklist to extract from the guide

1. Paper size, margins (binding margin may be wider), and whether page numbers sit inside the margins.
2. Font, size, line spacing for body, block quotes, footnotes, captions and bibliography.
3. Front matter order: title page, copyright, abstract, dedication, acknowledgments, table of contents, lists of tables and figures, abbreviations. Which pages are counted but not numbered.
4. Numbering: lowercase roman for front matter, arabic from chapter 1, position of numbers.
5. Heading levels and their format; chapters start on a new page.
6. Caption placement (table captions above, figure captions below is common) and numbering by chapter or continuous.
7. Bibliography and appendix rules.

### LaTeX

```latex
\documentclass[12pt,oneside]{report}
\usepackage[letterpaper,left=1.5in,right=1in,top=1in,bottom=1in]{geometry}
\usepackage{setspace}    % \doublespacing for body
\usepackage[nottoc]{tocbibind}  % bibliography in the TOC
\usepackage{caption}
\usepackage[hidelinks]{hyperref}

\begin{document}
\pagenumbering{roman}
% title page: \thispagestyle{empty}
% abstract, acknowledgments ...
\tableofcontents
\listoftables
\listoffigures
\clearpage
\pagenumbering{arabic}
\doublespacing
\include{chapters/ch1}
...
\end{document}
```

- Replace the geometry values with the school's numbers.
- Use `\singlespacing` or the `singlespace` environment for block quotes, captions and the bibliography if the guide asks.
- Change heading formats with `titlesec`, and TOC formats with `tocloft`, rather than hand editing.
- For PDF/A, use the `pdfx` package or convert after with a tool the library recommends, then check the file with a validator such as veraPDF.
- Check fonts are embedded: `pdffonts thesis.pdf` should show `yes` in the emb column for every font.

### Word

1. Define styles first: Normal, Heading 1 to 3, Caption, Block Quote, Bibliography. Never format headings by hand; the TOC is built from styles.
2. Link a multilevel list to the heading styles for numbered chapters (Home > Multilevel List > Define New, link each level to a heading style).
3. Use Layout > Breaks > Section Break (Next Page) between front matter and chapter 1. In the footer of the new section, turn off "Link to Previous", then Insert > Page Number > Format Page Numbers: roman for front matter, arabic starting at 1 for the body.
4. Use "Different First Page" only where the guide says chapter opening pages show no number or a different position.
5. Insert captions with References > Insert Caption, then Insert Table of Figures for each list. Update all fields (select all, F9) before export.
6. Export with File > Save As PDF, and tick the PDF/A option in Options if the repository requires it.

## Checks / Common mistakes

- Go through the checklist page by page on the exported PDF, not the editor view.
- Page numbers in the TOC match the PDF.
- Rotated (wide) pages keep the page number in the position the guide requires.
- No blank pages from stray breaks; no orphaned headings at page bottoms.
- Hyperlink boxes hidden; fonts embedded; PDF/A validates if required.
- Tell the student the graduate school's format reviewer has the final say.

## Output

- The template file or fixed document, and the checklist with each rule marked pass or needs work.
- Anything the student must confirm with the graduate school.
