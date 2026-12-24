---
name: steerco-pack
description: "Turns a project workplan and RAID log into a weekly steering committee update: computed status per workstream with date slip, an answer-first summary slide with decisions requested, milestones, changes since last week, the next two weeks, risks and issues, action titles, and a sponsor email. Use when the user asks for a \"steerco pack\", \"steering committee update\", \"weekly project status deck\", \"SteerCo slides\" or \"status report from the RAID log\"."
---

# SteerCo pack

Use this each week to build the steering committee update from the project's own data, not from memory or optimism.

## Inputs (ask for any missing)

- Workplan: task, workstream, owner, baseline end date, current forecast end date, status, % complete, milestone flag. Excel/CSV export from MS Project, Smartsheet, Asana, Jira or a spreadsheet.
- RAID log: ID, type (risk, assumption, issue, dependency), description, owner, impact, likelihood, mitigation, status, date raised, due date.
- Last week's pack (to compute what changed).
- Decisions the committee must take this week, with options.
- The report date and the committee's rating scale (default: On track / At risk / Late).

## Step 1: status per workstream (computed)

For each workstream:

- Slip in days for each open milestone = forecast end − baseline end (calendar days; say so).
- **Late**: any milestone past its baseline date and not complete, or forecast slip > 10 working days (or the user's threshold).
- **At risk**: forecast slip 1 to 10 days, or an open High risk / issue on the critical path, or tasks overdue with no new date.
- **On track**: no slip and no open High items. Never mark a workstream On track without the reason ("all 4 milestones forecast on baseline; no High RAID items").
- If the owner's self-reported status is better than the computed one, show both and the reason for the difference. The committee sees the computed one.

Overall status = the worst workstream status unless the user's governance says otherwise.

## Step 2: what changed

Compare with last week: status changes per workstream, milestones completed, new slips, new and escalated RAID items, closed items, decisions taken last week and their follow-ups.

## Step 3: write the pack

Every slide title is an **action title** that states the conclusion ("Data migration now 12 days late; go-live at risk without extra testers"), not a topic ("Data migration update").

Slides:

1. **Summary**: overall status and reason; two or three messages for the committee; decisions requested (each with options, recommendation, and the cost of not deciding this week).
2. **Workstream status**: table of workstream, status (computed), slip, reason, owner.
3. **Milestones**: baseline vs forecast for each milestone; completed this week; next 2 weeks due.
4. **What changed since last week**.
5. **Risks and issues**: new and escalated items only: ID, description, owner, impact, mitigation, due date. Sort by impact.
6. **Decisions** (one per slide if complex): context, options, recommendation, implications.
7. **Appendix**: closed RAID items, full milestone list.

Keep to 6 to 8 main slides.

## Step 4: build the file

- Deck outline in Markdown by default.
- A `.pptx` on request: use the pptx skill if available, or `python-pptx` (`Presentation()`, `slide_layouts[5]` for title-only, tables with `shapes.add_table(rows, cols, left, top, width, height)`). Use the client template if provided (`Presentation("template.pptx")`).
- Status colours: use the scale's colours and also the word (colour alone fails colour-blind readers and greyscale printing).

## Step 5: sponsor email

One paragraph, at most 120 words: overall status and reason, the top message, the decisions needed and by when, and a pointer to the pack.

## Output

```
# SteerCo <date>: <overall status> — <one-line reason>
## 1. <Action title>
- Status: ...
- Messages: 1) ... 2) ...
- Decisions requested: D1 <decision> — options A/B — recommend A — needed by <date>
## 2. <Action title> — Workstream status
| Workstream | Status | Slip (days) | Reason | Owner |
## 3. <Action title> — Milestones
| Milestone | Baseline | Forecast | Slip | Status |
Due next 2 weeks: ...
## 4. What changed since last week
## 5. <Action title> — Risks and issues
| ID | Type | Description | Owner | Impact | Mitigation | Due |
## Appendix

Sponsor email:
<paragraph>
```
