---
name: call-review
description: Turns sales call recordings and transcripts from Gong, Chorus, Zoom, Teams or other tools into structured deal notes, buyer quotes, qualification gaps (MEDDICC, BANT or the team's framework), risks, competitor mentions and next steps with owners and dates, plus a short follow-up email draft. Use when a user asks to summarize a sales call, review a Gong call, pull next steps from a transcript, update deal notes after a meeting, find risks in a deal, or coach a rep from a call.
---

# Call Review

Read a sales call transcript and produce notes a rep and manager can act on.

## When to use
- After a discovery, demo, negotiation or renewal call.
- Deal reviews that need evidence from what the buyer actually said.
- Coaching feedback on a rep's call.

## When not to use
- The call was recorded without the consent required where participants were located. Stop and flag it; recording consent rules vary by place, and questions about them go to legal.
- Performance or HR decisions about a person. Coaching notes are input, not a verdict.

## Before you start
1. The transcript file (VTT, SRT, TXT, DOCX or a Gong export) with speaker labels and timestamps if possible.
2. Context: account, opportunity stage, attendees and roles, call goal, prior notes.
3. The team's qualification framework and the fields their CRM uses.
4. Transcripts hold customer personal and business data. Keep them local or in the company's approved tools. Do not paste them into third-party tools.

If pulling from Gong through its API, use the company's API credentials and check Gong's current API documentation for the call list and transcript endpoints and required scopes. Do not guess endpoint paths.

## Workflow
1. Clean the transcript. Map speaker labels to names and sides (seller, buyer). Note sections with poor transcription quality; do not rely on them for quotes.
2. Summarize in five lines: who, why, what was decided, what is next, overall read.
3. Extract with timestamps:
   - Pain and impact in the buyer's words.
   - Decision process, criteria, people involved, timeline, budget signals.
   - Objections and how they were handled.
   - Competitors and alternatives named.
   - Commitments by each side.
4. Map to the framework. Example for MEDDICC:

   | Element | Evidence (quote, time) | Status: known / partial / unknown |
   |---|---|---|
   | Metrics | | |
   | Economic buyer | | |
   | Decision criteria | | |
   | Decision process | | |
   | Identify pain | | |
   | Champion | | |
   | Competition | | |

   Mark unknowns plainly. Do not infer a champion from politeness.
5. Risks. List each with evidence and a suggested action: single-threaded, no access to the economic buyer, vague timeline, unaddressed objection, competitor preferred, legal or security review not started.
6. Next steps: action, owner, due date. Only include what was agreed or is clearly needed; label suggestions as suggestions.
7. Follow-up email draft to the buyer: thanks, recap of their priorities in their words, agreed next steps with dates, open questions. Keep internal risk notes out of it.
8. Optional coaching: talk-to-listen balance if timestamps allow, questions asked, moments where a pain was not explored, and one or two specific suggestions.

## Checks / Common mistakes
- Every claim in the notes ties to a quote or timestamp. No invented commitments or numbers.
- Quotes are exact. Mark paraphrases as paraphrases.
- Separate what the buyer said from the rep's interpretation.
- Internal notes and the customer email are different documents.
- Do not record sensitive personal details about attendees beyond their business role.

## Output
- Deal notes: summary, framework table, risks, next steps.
- Key quotes with timestamps.
- Follow-up email draft.
- Suggested CRM field updates, for the user to confirm before writing.
