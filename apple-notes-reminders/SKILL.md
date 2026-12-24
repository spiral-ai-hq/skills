---
name: apple-notes-reminders
description: Reads and writes Apple Notes and Apple Reminders on a Mac using AppleScript or JavaScript for Automation (JXA) through osascript, and the Shortcuts app with the shortcuts command-line tool, including listing folders and notes, creating notes with HTML bodies, searching note text, creating reminders with due dates and lists, completing reminders, and exporting both to text or CSV. Use when someone asks to "add this to Apple Notes", "export my notes", "create reminders from this list", "show my overdue Reminders", "automate Notes or Reminders on my Mac" or "run a Shortcut from the terminal".
---

# Apple Notes and Reminders (macOS)

Script Apple Notes and Reminders on the user's Mac to capture, find, export and tidy notes and to-dos.

## When to use
- On a Mac, when the user wants notes or reminders created, searched, exported or updated by script.

## When not to use
- No Mac available. iCloud has no public API for Notes or Reminders; on iPhone or iPad, suggest a Shortcut the user runs there.
- Locked (password protected) notes: scripts cannot read them.

## Before you start
Check:
1. macOS, and that Notes and Reminders are set up with the accounts the user wants (iCloud, On My Mac, Exchange, Gmail).
2. Permissions: the first run asks to allow the terminal or app to control Notes or Reminders (System Settings > Privacy & Security > Automation), and Reminders access may also be listed under Privacy & Security > Reminders.
3. Which account and folder or list to use. Names can repeat across accounts.
4. Open Script Editor > File > Open Dictionary for Notes and Reminders to confirm the terms on this macOS version.

Notes and reminders are personal data. Keep exports on the Mac; do not send them to other services unless the user asks.

## Workflow
1. **Run scripts** with `osascript script.applescript` or `osascript -l JavaScript script.js`.
2. **List Notes folders and notes.**
   ```applescript
   tell application "Notes"
     get name of every folder of account "iCloud"
     get name of every note of folder "Work" of account "iCloud"
   end tell
   ```
3. **Create a note.** The body is HTML; the first line becomes the title.
   ```applescript
   tell application "Notes"
     make new note at folder "Work" of account "iCloud" with properties ¬
       {body:"<h1>Meeting 12 Jan</h1><ul><li>Decide budget</li></ul>"}
   end tell
   ```
   Escape `&`, `<` and `>` in user text before building HTML.
4. **Search and export.** Get `name`, `body` (HTML) or `plaintext`, `creation date` and `modification date` of notes whose `plaintext contains "invoice"`. Write to Markdown or CSV files locally. Large libraries are slow; filter by folder first.
5. **Reminders: list and create.**
   ```applescript
   tell application "Reminders"
     get name of every list
     tell list "Errands"
       make new reminder with properties {name:"Buy stamps", body:"Post office", due date:(current date) + 1 * days}
     end tell
   end tell
   ```
   Other properties include `priority`, `remind me date` and `completed`. Check the dictionary; newer features such as tags, sections and subtasks may not be scriptable.
6. **Query reminders.** `reminders of list "Errands" whose completed is false`, then filter by `due date` for overdue ones. Mark done with `set completed of r to true`.
7. **Shortcuts.** For actions AppleScript cannot reach, build a Shortcut in the Shortcuts app and run it from the terminal:
   ```bash
   shortcuts list
   shortcuts run "Add Reminder From Text" --input-path items.txt
   ```
   Check `shortcuts help run` for options on the installed version.
8. **Confirm** changes by reading back the created items and showing them to the user.

## Checks / Common mistakes
- Account names differ ("iCloud", "On My Mac"); list them first.
- Date handling: build dates with `current date` and arithmetic, or set components; string dates depend on locale.
- Scripts against thousands of notes can time out; use `with timeout of 600 seconds` and narrow the scope.
- Deleting notes moves them to Recently Deleted, but get approval before any delete.
- Do not overwrite a note body without a backup; the HTML replaces all content including attachments.

## Output
- What was created, changed or exported, with counts and file paths.
- The script used, so the user can rerun it or add it to a Shortcut.
