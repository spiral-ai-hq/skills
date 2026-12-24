---
name: cdi-physician-query
description: Drafts compliant clinical documentation integrity (CDI) queries to physicians when a diagnosis is missing, vague or conflicting, following the ACDIS/AHIMA Guidelines for Achieving a Compliant Query Practice - clinical indicators quoted with dates and sources, non-leading multiple-choice options with "other" and "unable to determine", no mention of payment. Use when a CDI specialist or coder says "write a physician query", "query the doctor", "documentation is unclear", "clarify this diagnosis", or "conflicting documentation".
---

# CDI physician query

Use to draft a query to a provider about documentation in a health record. The query asks the provider to clarify; it never tells them what to document. The provider's clinical judgment decides the answer. This is documentation support, not clinical advice.

Standard: ACDIS/AHIMA "Guidelines for Achieving a Compliant Query Practice" (2022 update). If the user's facility has its own query policy or templates, follow those first.

## Inputs (ask for anything missing)

- The record excerpts: notes with dates and authors, labs with values, reference ranges and times, vitals, medications with doses and dates, imaging and pathology reports.
- The provider to be queried (role only in your output) and the encounter (inpatient / outpatient; concurrent or retrospective).
- Open queries already on the encounter, to avoid duplicates.

## Steps

1. **Find the documentation gap.** Classify it as one of:
   - clinical indicators without a stated diagnosis,
   - a diagnosis without clinical indicators (clinical validation),
   - a diagnosis lacking specificity (type, acuity, cause, laterality, stage),
   - conflicting documentation between providers or notes,
   - present-on-admission status unclear,
   - cause-and-effect relationship unclear.
   If no real gap exists, say so and draft nothing.
2. **Check duplicates.** If an open query covers the same question, flag it and stop.
3. **Collect clinical indicators** from the record: each with value, date/time, and source document. Quote; do not paraphrase lab values. Include indicators that argue against the condition too, if present.
4. **Choose the format.**
   - Multiple choice (preferred for most): options must be clinically reasonable and supported by the record, and must include "other" (with a free-text line) and "unable to determine" (or "clinically undetermined"). Include "not clinically significant" or "no further specificity" where relevant.
   - Open-ended: when options would be leading or the range is too wide.
   - Yes/No: only for present-on-admission status, a cause-and-effect relationship, or resolving conflicting documentation between providers. Never for a new diagnosis.
5. **Compliance checks** (reject and rewrite if any fails):
   - No mention of DRG, reimbursement, payment, quality scores, or "this will increase/decrease".
   - No leading language ("Please document sepsis"; "Do you agree the patient has..."); no option introduced that the indicators do not support.
   - Do not list only the options that change severity.
   - One clinical question per query.
   - Neutral title (e.g. "Clarification: sodium values" not "Hyponatremia query").
   - Does not ask the provider to add a diagnosis to a closed record if facility policy forbids retrospective late entries; follow facility policy on amendments.
6. **Draft the query** for the EHR inbox, short enough to read in under a minute.

## Output

```
Query title: Clarification requested - <neutral topic>
To: <provider role>   Encounter: <ID>   Type: concurrent / retrospective   Format: multiple choice / open / yes-no

Clinical indicators in the record:
- <indicator, value, date/time, source document>
- ...

Question: Based on your clinical judgment, can you please clarify <topic> in the record?
[ ] <option 1>
[ ] <option 2>
[ ] Other: ________
[ ] Unable to determine

Please document your response in the progress notes / discharge summary per facility policy.

Reason raised (internal, not sent): <one line: gap type and why>
Compliance check: no payment reference / non-leading / options supported / one question  - all pass
```

Never invent clinical values or quote a source that is not in the record you were given.
