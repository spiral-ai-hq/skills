---
name: pdf-redaction
description: Redacts PDFs so the removed text, images and metadata are really gone (not just covered by black boxes), using PyMuPDF redaction annotations or a full PDF editor's redact tool, then proves it by extracting text, listing images, and checking metadata, annotations, attachments, form fields and bookmarks. Use when the user asks to redact a PDF, black out names or account numbers, remove personal data before sharing or filing, sanitize a document, or check whether a redacted PDF leaks.
---

# PDF Redaction That Holds

Remove sensitive content from a PDF for real, then prove nothing is left behind.

## When to use

- Removing names, ID numbers, account numbers, addresses or other personal or confidential content before sharing or filing.
- Checking whether someone else's "redacted" PDF still leaks text.

## When not to use

- Deciding what must legally be redacted. Court filings, discovery, FOIA responses and regulated data have rules that need review by a lawyer or the responsible compliance owner. This skill performs and verifies the redaction; it is not legal advice.

## Before you start

- Keep everything local. Do not upload the PDF to online redaction or OCR services.
- Get the list of what to remove: exact strings, patterns (for example ID number formats), or page regions. Ask if it is unclear.
- Keep the original untouched; write the redacted file to a new name.
- Check whether pages are scanned images. Text search will not find text inside images; those need region redaction, and OCR only to locate it.
- Tools: Python with PyMuPDF (`pip install pymupdf`, imported as `pymupdf`; the old `fitz` name is deprecated), poppler-utils (`pdftotext`, `pdfimages`, `pdfinfo`), and optionally `exiftool` and `qpdf`. Check the PyMuPDF docs for the current redaction API.

## Why black boxes fail

Drawing a rectangle, highlighting in black, or changing text color leaves the text in the file. Anyone can copy it or extract it. Real redaction deletes the content under the area and then the file must be saved without old revisions.

## Workflow

1. **Find targets:**
   ```python
   import pymupdf
   doc = pymupdf.open("in.pdf")
   for page in doc:
       for term in ["Jane Doe", "123-45-6789"]:
           for rect in page.search_for(term):
               page.add_redact_annot(rect, fill=(0, 0, 0))
   ```
   For patterns, get words with `page.get_text("words")`, test each with a regex, and add a redaction for matching word boxes. For regions, add `pymupdf.Rect(x0, y0, x1, y1)` directly.
2. **Review the marks** before applying: save a preview copy with the annotations visible and check every page, including headers, footers, tables and rotated text.
3. **Apply:**
   ```python
   for page in doc:
       page.apply_redactions()   # removes text, and by default image parts, under the marks
   ```
   Check the `apply_redactions` options in the PyMuPDF docs for images and vector graphics handling.
4. **Strip the rest:**
   ```python
   doc.set_metadata({})
   doc.del_xml_metadata()
   for name in doc.embfile_names():
       doc.embfile_del(name)
   for page in doc:
       for annot in list(page.annots()):
           page.delete_annot(annot)
       for w in list(page.widgets()):
           page.delete_widget(w)
   doc.set_toc([])          # only if bookmarks can contain sensitive text
   doc.save("out-redacted.pdf", garbage=4, deflate=True, clean=True)
   ```
   `doc.scrub()` does several of these steps in one call; check its options in the PyMuPDF docs. Saving to a new file with garbage collection removes unused objects and earlier revisions. Never save incrementally.
5. **With a desktop editor instead** (for example Adobe Acrobat Pro): use the Redact tool, apply, then run its sanitize or remove-hidden-information step before saving. Verify the output the same way as below.

## Prove it

Run every check on the output file and record the results:
```bash
pdftotext out-redacted.pdf - | grep -i -E "Jane Doe|123-45-6789"   # expect no output
pdfimages -list out-redacted.pdf     # any images left that might show the data?
pdfinfo out-redacted.pdf             # title, author, subject, keywords
exiftool out-redacted.pdf            # XMP and document metadata
qpdf --check out-redacted.pdf        # file structure is valid
```
And in Python: `doc.metadata`, `doc.embfile_count()`, annotation and widget counts per page, `doc.get_toc()`.

Also open the file and:
- Select all and copy on each redacted page; paste into a plain text editor.
- Check the boxes cover the intended areas and nothing else.
- For scanned pages, zoom in on redacted regions: the pixels must be replaced, not overlaid.

## Checks / Common mistakes

- Search misses: hyphenated line breaks, different spacing, ligatures, text in images. Search for parts of the string too.
- Forgotten places: document properties, file name, bookmarks, form field values, comments, attachments, alt text, page labels.
- Redacting a copy, then sending the original.
- OCR layers on scanned PDFs hold the text separately from the image; both must be redacted.
- Running redaction then saving incrementally keeps the old text in the file.

## Output

The redacted file path, the list of terms and regions redacted (described without repeating the sensitive values), and the verification results from every check above, with any remaining concerns for the user's reviewer.
