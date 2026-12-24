---
name: keynote
description: Builds and edits Apple Keynote presentations on a Mac by scripting Keynote with AppleScript or JavaScript for Automation (JXA) through osascript, including creating documents from themes, adding slides from master slides, setting title and body text, presenter notes, adding images, reading slide content, and exporting to PDF, PowerPoint or images. Use when someone asks to "automate Keynote", "make a Keynote deck from this outline", "export Keynote to PDF or pptx", "read the text from my .key file", or "batch update Keynote slides with AppleScript".
---

# Keynote (AppleScript and JXA)

Script Apple Keynote on macOS to create, fill, read and export decks.

## When to use
- On a Mac with Keynote installed, when the user wants a Keynote deck built or changed by script.
- Batch export of .key files to PDF, PowerPoint or images.

## When not to use
- No Mac available: Keynote cannot be scripted elsewhere. Offer a .pptx or Google Slides route.
- Fine visual design; script the structure and text, then let the user polish.

## Before you start
Check:
1. macOS and Keynote are installed (`osascript -e 'id of application "Keynote"'` returns `com.apple.iWork.Keynote`).
2. Automation permission: the first run prompts the terminal or app to control Keynote. If refused, the user enables it in System Settings > Privacy & Security > Automation.
3. Which theme to use and its master slide names. Names differ by theme and Keynote version, so list them first (step 2).
4. Open Script Editor > File > Open Dictionary > Keynote to confirm the exact terms for this version. Do not guess commands.

## Workflow
1. **Run scripts** with `osascript file.applescript`, or `osascript -l JavaScript file.js` for JXA.
2. **List themes and masters.**
   ```applescript
   tell application "Keynote"
     get name of every theme
     tell front document to get name of every master slide
   end tell
   ```
3. **Create a deck and slides.**
   ```applescript
   tell application "Keynote"
     activate
     set doc to make new document with properties {document theme:theme "White"}
     tell doc
       set s to make new slide with properties {base slide:master slide "Title & Bullets"}
       set object text of default title item of s to "Quarterly review"
       set object text of default body item of s to "Revenue up" & return & "Churn down"
       set presenter notes of s to "Open with the revenue chart."
     end tell
   end tell
   ```
   Use `return` (or linefeed) between bullet lines. A new document starts with one slide; delete or reuse it.
4. **JXA equivalent.**
   ```javascript
   const k = Application("Keynote");
   const doc = k.Document({documentTheme: k.themes["White"]});
   k.documents.push(doc);
   const s = k.Slide({baseSlide: doc.masterSlides["Title & Bullets"]});
   doc.slides.push(s);
   s.defaultTitleItem.objectText = "Quarterly review";
   ```
5. **Images.** Add with `make new image with properties {file:POSIX file "/path/img.png"}` inside a slide, then set `position`, `width` and `height`. Confirm the property names in the dictionary.
6. **Read content.** Loop slides and read `object text` of `default title item`, `default body item`, every `text item`, and `presenter notes`. Some layouts have no title or body item; wrap reads in `try`.
7. **Export.**
   ```applescript
   tell application "Keynote"
     export front document to POSIX file "/Users/me/out.pdf" as PDF
   end tell
   ```
   Other formats include `Microsoft PowerPoint`, `slide images` and `QuickTime movie`; export options (image format, compression) vary by version, so check the dictionary.
8. **Save.** `save front document in POSIX file "/Users/me/deck.key"`. Close with `close front document saving no` only after saving.
9. **Check.** Export a PDF and look at every page.

## Checks / Common mistakes
- Theme and master slide names are localized and change between versions; always list them before use.
- Paths: use full POSIX paths; `~` is not expanded inside AppleScript strings.
- Long scripts can time out; wrap in `with timeout of 600 seconds ... end timeout`.
- Keynote must not show a modal dialog (for example a missing font warning) or scripts stall.
- Text overflow is silent; check the export.
- Fonts and layouts may shift when exporting to PowerPoint; tell the user.

## Output
- The saved .key file path and an exported PDF for review.
- The script used, so it can be rerun or edited.
