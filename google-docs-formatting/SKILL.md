---
name: google-docs-formatting
description: Edits Google Docs with real formatting through the Google Docs API (documents.get and documents.batchUpdate) - inserts text, applies named heading styles and text styles, builds bulleted and numbered lists, inserts and fills tables, replaces placeholder text in templates, and adds comments through the Google Drive API. Use when the user wants to generate or update a Google Doc programmatically, fill a Docs template, format a report in Google Docs, or mentions the Docs API, batchUpdate, docs.google.com document IDs, or Apps Script DocumentApp.
---

# Google Docs Formatting via the API

Write and format Google Docs from code without breaking the document's structure or indexes.

## When to use

- Generating reports or letters into Google Docs.
- Filling a template doc (placeholders like `{{client_name}}`).
- Applying headings, lists and tables to text produced elsewhere.

## When not to use

- One-off manual edits: just edit the doc.
- Word files: use a .docx library instead.

## Before you start

- The document ID (the long string in `docs.google.com/document/d/<ID>/edit`).
- Credentials: a service account or OAuth client with the Docs scope (and Drive scope for copying files and comments). A service account only sees docs shared with its email.
- Whether to edit the doc in place or copy a template first (Drive API `files.copy`).
- Check the current Google Docs API reference for request names and fields; the API adds features (for example document tabs) over time.

## Key concepts

- A document body is a list of structural elements (paragraphs, tables, section breaks). Every character has an index. The body starts at index 1.
- `batchUpdate` takes a list of requests applied in order. Inserting text shifts every later index.
- Easiest safe pattern: insert content in one pass, then read the doc back with `documents.get` and compute ranges for styling. Or work from the end of the document toward the start so earlier indexes do not move.
- Style updates take a `fields` mask naming exactly what to change.

## Workflow

1. **Read the document** to find indexes:
   ```python
   from googleapiclient.discovery import build
   docs = build("docs", "v1", credentials=creds)
   doc = docs.documents().get(documentId=DOC_ID).execute()
   end = doc["body"]["content"][-1]["endIndex"]
   ```
2. **Insert text and style it in one batch** (indexes computed before sending):
   ```python
   title = "Quarterly Report\n"
   body = "Revenue grew this quarter.\n"
   reqs = [
     {"insertText": {"location": {"index": 1}, "text": title + body}},
     {"updateParagraphStyle": {
        "range": {"startIndex": 1, "endIndex": 1 + len(title)},
        "paragraphStyle": {"namedStyleType": "HEADING_1"},
        "fields": "namedStyleType"}},
     {"updateTextStyle": {
        "range": {"startIndex": 1 + len(title), "endIndex": 1 + len(title) + 7},
        "textStyle": {"bold": True},
        "fields": "bold"}},
   ]
   docs.documents().batchUpdate(documentId=DOC_ID, body={"requests": reqs}).execute()
   ```
   Indexes count UTF-16 code units, so emoji and some symbols take two.
3. **Lists:** insert the lines, then apply bullets to their range:
   ```python
   {"createParagraphBullets": {
      "range": {"startIndex": s, "endIndex": e},
      "bulletPreset": "BULLET_DISC_CIRCLE_SQUARE"}}   # or NUMBERED_DECIMAL_ALPHA_ROMAN
   ```
   Leading tab characters in the inserted lines set nesting levels when bullets are created.
4. **Tables:** `insertTable` with `rows`, `columns` and a `location`, then `documents.get` again to find each cell's start index, and insert cell text from the last cell back to the first.
   ```python
   {"insertTable": {"rows": 3, "columns": 2, "location": {"index": idx}}}
   ```
   Style cells with `updateTableCellStyle`; header styling is done per cell.
5. **Templates:** copy the template with Drive `files.copy`, then use `replaceAllText`:
   ```python
   {"replaceAllText": {
      "containsText": {"text": "{{client_name}}", "matchCase": True},
      "replaceText": "Acme"}}
   ```
   Style the placeholder in the template the way the value should look, then check the result in the browser.
6. **Comments** are not part of the Docs API. Use the Drive API: `comments.create` on the file ID with a `fields` parameter (for example `fields="id,content"`). Comments created through the API are not reliably anchored to a text range in Docs; put the quoted text in the comment body.
7. **Apps Script alternative** for users inside Google Workspace: `DocumentApp.openById(id).getBody()` with `appendParagraph(...).setHeading(DocumentApp.ParagraphHeading.HEADING1)`, `appendListItem`, `appendTable`.

## Checks / Common mistakes

- Off-by-one ranges: an `endIndex` is exclusive. Styling a paragraph range must include its newline.
- Sending many separate `batchUpdate` calls instead of one batch hits rate limits; batch requests.
- You cannot insert at the very end index of the body segment; insert at `end - 1`.
- Named styles (HEADING_1) keep the doc's theme; avoid hard-coding fonts per run unless asked.
- Docs with tabs: read with `includeTabsContent=True` and target the right tab ID.
- Read the doc back after writing and spot-check the result in the browser.
- Do not send personal or confidential document content to other third-party services while processing.

## Output

The script or request list used, the document link, and a short note of what was inserted and formatted.
