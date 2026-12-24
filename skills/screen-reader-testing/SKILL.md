---
name: screen-reader-testing
description: Tests a website or web app with screen readers, mainly VoiceOver on macOS and iOS and NVDA on Windows, using written test scripts per user task, the key commands for each, what correct announcements sound like, and how to file accessibility issues with WCAG references, expected and actual output and steps to reproduce. Use when a user asks to test with a screen reader, check VoiceOver or NVDA behavior, verify ARIA labels, landmarks, headings or form errors, or write accessibility bug reports.
---

# Screen Reader Testing

Check that people using screen readers can complete real tasks, and file issues developers can fix.

## When to use
- Before release of a new page, flow or component.
- Verifying a fix for an accessibility bug.
- Supplementing automated checks (axe, Lighthouse), which catch only part of the issues.

## When not to use
- As a formal conformance audit or legal compliance statement. Those need a qualified accessibility auditor, and test results are not legal advice.

## Before you start
1. The URL, environment and test account, and the user tasks to cover (sign in, search, checkout, submit a form).
2. Pairings to test. Common ones: VoiceOver with Safari on macOS and iOS, NVDA with Firefox or Chrome on Windows. Add JAWS or TalkBack if the audience needs them.
3. Versions of OS, browser and screen reader. Record them in every report.
4. Run an automated scan first and fix obvious issues, so screen reader time goes to what tools miss.

## Key commands
VoiceOver on macOS (VO = Control + Option):
- Turn on or off: Command + F5.
- Next or previous item: VO + Right or Left Arrow. Activate: VO + Space.
- Rotor (headings, links, landmarks, form controls): VO + U.
- Read from here: VO + A.

VoiceOver on iOS: swipe right or left to move, double-tap to activate, rotate two fingers for the rotor.

NVDA (NVDA key = Insert, or Caps Lock if set):
- Browse mode quick keys: H headings, 1 to 6 heading levels, D landmarks, K links, F form fields, B buttons, T tables. Shift moves back.
- Elements list: NVDA + F7. Say all: NVDA + Down Arrow. Stop speech: Control.
- Toggle browse and focus mode: NVDA + Space.
- Speech Viewer (Tools menu) shows spoken text, useful for copying into reports.

Check the current VoiceOver User Guide and NVDA User Guide for the installed version if a command does not work.

## Workflow
1. Write a script per task: start point, steps, and what should be announced at each step (name, role, state, value).
2. Run each task three ways: Tab key only, screen reader reading order (next item), and quick navigation (headings, landmarks, form fields).
3. Listen for:
   - Page title announced on load and on single-page route changes.
   - One `h1`, logical heading levels, main landmarks (banner, navigation, main, contentinfo).
   - Every control has a clear name and correct role: "Search, button" not "button" or "clickable".
   - States: expanded or collapsed, selected, checked, disabled, current page.
   - Form fields: label, required, format hints, and errors announced when they appear and tied to the field.
   - Dynamic updates (toasts, cart counts, results) announced through live regions without stealing focus.
   - Dialogs: focus moves in, stays in, Escape closes, focus returns to the trigger.
   - Images: useful alt text, decorative images silent.
   - Tables: headers announced with cells.
4. Note exact output (copy from Speech Viewer for NVDA, or write it down for VoiceOver) and the step.
5. File each issue:

```
Title: [Component] What fails for screen reader users
Environment: OS, browser, screen reader and versions
Steps: 1. ... 2. ...
Expected announcement/behavior: ...
Actual announcement/behavior: ...
WCAG: e.g. 4.1.2 Name, Role, Value (Level A)
Impact: blocks task / slows task / annoyance
Suggested fix: e.g. add aria-expanded to the menu button
```

## Checks / Common mistakes
- Do not test only with the mouse while the screen reader runs; use its own navigation.
- Behavior differs between pairings. Report which pairing a bug appears in.
- Prefer native HTML elements over ARIA in suggested fixes. Wrong ARIA is worse than none.
- Hidden text and `aria-label` can mismatch the visible label. The accessible name should include the visible text (WCAG 2.5.3).
- Do not include real user data from production in screenshots or recordings.
- Recheck each fix with the same script and pairing.

## Output
- Test scripts per task.
- Results per task and pairing: pass, fail, notes.
- Issues filed or drafted with WCAG references and severity.
- A short summary of blocking issues first.
