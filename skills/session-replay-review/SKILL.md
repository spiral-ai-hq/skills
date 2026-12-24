---
name: session-replay-review
description: Reviews session replays and behavior analytics to find where users struggle, such as rage clicks, dead clicks, error clicks, U-turns, dead ends and funnel drop-offs, then writes a prioritized findings report with evidence. Use when a user asks to analyze session recordings or heatmaps in tools like Microsoft Clarity, Hotjar, FullStory, PostHog, LogRocket or Smartlook, to explain why a funnel step or checkout converts poorly, to run a UX friction audit, or to turn a batch of replays into design fixes.
---

# Session Replay Review

Turns a pile of session recordings into a short list of friction points, each backed by clips, counts and a suggested fix.

## When to use

- A funnel step, form or page underperforms and the team wants to know why.
- A UX audit needs evidence from real sessions, not opinions.
- After a release, to check whether a change created new friction.

## When not to use

- To identify or follow a specific person. Replays are for patterns, not individuals.
- When there is no traffic yet. Use moderated usability tests instead.
- To prove a causal effect. Replays suggest causes; an A/B test confirms them.

## Before you start

Ask the user for:

1. The tool in use and how you can see the data: exported clips, screenshots, CSV exports, or shared dashboard links. Do not ask for account passwords.
2. The question: which page, flow or funnel step, and the date range.
3. The baseline metric: conversion or completion rate for that step, and how it is measured.
4. Segments that matter: device type, new vs returning, traffic source, browser.
5. Privacy setup: confirm input masking is on and that recordings exclude sensitive fields (passwords, payment data, health data). If replays show personal data, keep notes local and refer to sessions by ID only. Never paste replay content into other third-party tools.

## Workflow

1. **Start from numbers, not clips.** Pull the funnel or page metrics first. Find the step with the largest drop and the segment where it is worst (often mobile or one browser).
2. **Use the tool's friction filters.** Most tools tag sessions with signals. Names vary, so check the vendor's docs for the current filter names. Common ones:
   - Rage clicks: repeated fast clicks on one spot.
   - Dead clicks: clicks that cause no change, often on things that look clickable.
   - Error clicks or JavaScript errors tied to a click.
   - Quick backs or U-turns: user leaves and returns within seconds.
   - Excessive scrolling or thrashing cursor.
   - Form abandonment and field-level drop-off, where the tool supports it.
3. **Sample deliberately.** Filter to the problem step and segment, then watch 15 to 30 sessions. Include some that converted as a contrast set. Use 2x speed and skip inactivity.
4. **Log each observation in a table** as you watch:

   | Session ID | Segment | Page/step | Timestamp | What happened | Signal | Severity |
   |---|---|---|---|---|---|---|

   Write what the user did, not what they felt. "Tapped the grey 'Apply' text four times; nothing happened" beats "user was confused".
5. **Cluster.** Group observations into issues. An issue needs to show up in at least three sessions, or once with a blocking error, before it goes in the report.
6. **Size each issue.** Use the tool's filters or heatmaps to count how many sessions show the same signal on that element in the date range. Report it as "about N of M sessions on mobile checkout" rather than a guess.
7. **Check heatmaps and scroll maps** for the same pages: clicks on non-links, important content below the average fold, ignored calls to action.
8. **Cross-check with errors.** Match JavaScript errors or failed network requests (from the replay's console tab, if captured, or the error tracker) to the friction points. A rage click on a button that throws an error is a bug, not a design issue.
9. **Rank** by reach (sessions affected) times impact (blocks completion, slows it, or annoys) and by effort to fix.
10. **Propose fixes and a test.** For each top issue, suggest the smallest change and how to verify it: the same filter after release, or an A/B test.

## Checks / Common mistakes

- Do not generalize from one dramatic session. State the count.
- Rage clicks are sometimes normal behavior, such as quantity steppers or carousels. Watch before you flag.
- Bots and internal staff inflate sessions. Exclude internal IPs or test accounts where the tool allows it.
- Sampling: many tools record only a share of sessions. Say so when sizing an issue.
- Masked fields hide what users typed. Infer from field-level behavior, not content.
- Replays can mis-render dynamic content, canvas or iframes. If the replay looks broken, confirm on the live site before blaming the design.
- Consent: recordings should follow the site's cookie and privacy notice. If the user is unsure, flag it for their privacy lead.

## Output

A short report:

1. Scope: pages, date range, segments, number of sessions watched and total in the filter.
2. Top issues, ranked, each with: description, evidence (session IDs and timestamps, counts), likely cause, suggested fix, how to verify.
3. Smaller issues and open questions.
4. The observation table as an appendix or attached file.

No user names, emails or other personal data in the report; cite session IDs only.
