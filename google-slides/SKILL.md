---
name: google-slides
description: Builds and edits Google Slides presentations programmatically with the Google Slides API, using presentations.create, presentations.get and presentations.batchUpdate requests such as createSlide with predefined layouts, insertText, replaceAllText for templates, createImage, createShape, updateTextStyle, createSheetsChart and refreshSheetsChart, plus Drive API copy and PDF export. Use when someone asks to "generate a Google Slides deck", "fill a Slides template from data", "add a chart from Google Sheets to slides", "update text across slides", "automate a weekly report deck", or work with a docs.google.com/presentation link.
---

# Google Slides (API)

Create, fill and update Google Slides decks through the Slides API, in a way that keeps the template's look.

## When to use
- Generating decks from data or a template.
- Bulk edits: replacing text, swapping images, refreshing linked Sheets charts.

## When not to use
- PowerPoint (.pptx) files on disk; use a pptx library.
- One-off visual design work a person can do faster by hand.

## Before you start
Check:
1. Auth: OAuth with scope `https://www.googleapis.com/auth/presentations` (plus `https://www.googleapis.com/auth/drive` or `drive.file` to copy or export files), or a service account the deck is shared with.
2. The presentation ID (from the URL `docs.google.com/presentation/d/PRESENTATION_ID/edit`).
3. Whether to edit in place or copy a template first. Default to copying.
4. Client library: Python `google-api-python-client` (`build("slides", "v1")`), Node `googleapis`, or Apps Script `SlidesApp`.

## Workflow
1. **Copy the template** with the Drive API: `files.copy` on the template ID, with a new name. Work on the copy.
2. **Read structure.** `presentations.get` returns `slides`, `layouts` and `masters`, each with `objectId`s and `pageElements`. Find placeholders by `shape.placeholder.type` (`TITLE`, `BODY`, `SUBTITLE`) or by template tags like `{{client_name}}`.
3. **Send changes in one `batchUpdate`.** Requests run in order and the batch is atomic.
   ```python
   requests = [
     {"createSlide": {
        "objectId": "slide_summary_01",
        "slideLayoutReference": {"predefinedLayout": "TITLE_AND_BODY"},
        "placeholderIdMappings": [
          {"layoutPlaceholder": {"type": "TITLE"}, "objectId": "summary_title"},
          {"layoutPlaceholder": {"type": "BODY"}, "objectId": "summary_body"}]}},
     {"insertText": {"objectId": "summary_title", "text": "Q3 summary"}},
     {"insertText": {"objectId": "summary_body", "text": "Revenue up\nChurn down"}},
     {"replaceAllText": {"containsText": {"text": "{{client_name}}", "matchCase": True},
                         "replaceText": "Acme Ltd"}},
   ]
   slides.presentations().batchUpdate(presentationId=pid, body={"requests": requests}).execute()
   ```
   Custom template layouts are referenced with `layoutId` instead of `predefinedLayout`.
4. **Images.** `createImage` with a `url` that Google can fetch publicly (or a short-lived signed URL), plus `elementProperties` (`pageObjectId`, `size`, `transform`). To fill a placeholder shape, use `replaceAllShapesWithImage` with a tag and `imageReplaceMethod` `CENTER_INSIDE` or `CENTER_CROP`. Check the current image size and format limits in the API docs.
5. **Charts.** `createSheetsChart` with `spreadsheetId`, `chartId` and `linkingMode` `LINKED` (refreshable) or `NOT_LINKED_IMAGE`. Later, `refreshSheetsChart` with the chart's objectId updates it from Sheets. Get `chartId` from the Sheets API `spreadsheets.get` (`sheets[].charts[].chartId`).
6. **Styling.** `updateTextStyle` and `updateParagraphStyle` with a `fields` mask (for example `"bold,fontSize"`); `updateShapeProperties` for fills. Prefer theme fonts and colors over hard-coded ones.
7. **Tables.** `createTable`, then `insertText` with `cellLocation` per cell.
8. **Remove leftovers.** `deleteObject` for unused template slides or empty placeholders.
9. **Notes.** Speaker notes live in each slide's `slideProperties.notesPage`; insert text into the notes page's body placeholder (`notesProperties.speakerNotesObjectId`).
10. **Export.** Drive API `files.export` with `mimeType="application/pdf"` (or the pptx MIME type) to deliver a file.
11. **Check visually.** `presentations.pages.getThumbnail` returns a PNG URL per slide; look at each one.

## Checks / Common mistakes
- `objectId` you assign must be unique and 5 to 50 characters from the allowed set; check the API reference.
- Text indexes: inserting changes later indexes; do deletes before inserts or work back to front.
- `replaceAllText` touches every slide; use `pageObjectIds` to limit it.
- Text overflowing a box is not an error; check thumbnails.
- Respect rate limits; batch requests instead of one call per change. Read the Slides API usage limits page.
- Do not put personal data in public image URLs.

## Output
- The deck link, a list of slides created or changed, and thumbnails or a PDF for review.
- The script or request JSON used, so it can be rerun.
