---
name: plain-language-discharge
description: Rewrites hospital or clinic discharge instructions at a target reading level (default 6th grade) with teach-back questions, keeping every medication, dose, warning sign and follow-up exactly as written, and reports readability before and after. Use when a nurse, educator or clinician says "make these discharge instructions easier to read", "plain language", "patient-friendly version", "lower the reading level", or "add teach-back questions".
---

# Plain-language discharge instructions

Use to rewrite discharge or after-visit instructions so patients can understand them. This changes wording only, never clinical content. The rewritten version must be reviewed and approved by the responsible clinician before it is given to a patient; say so in your output. It is not medical advice.

Guidance followed: CDC Clear Communication Index, AHRQ Health Literacy Universal Precautions Toolkit (teach-back), and the US Federal Plain Language Guidelines.

## Inputs (ask for anything missing)

- The original instructions, complete (including medication list and follow-up section). Remove the patient's name and identifiers, or ask the user to.
- Target reading level (default: 6th grade) and language. If a language other than English is requested, say the translation needs review by a qualified medical interpreter or translator.
- Any facility template the output must fit.

## Rules for clinical content (never break these)

- Keep every medication name, strength, dose, route, frequency, duration, start/stop instruction and "do not take" instruction exactly. Brand and generic names stay as written; you may add a plain description after ("metoprolol (a heart and blood pressure medicine)") only if the original says what it is for.
- Keep every warning sign, threshold (e.g. temperature 101 F / 38.3 C, weight gain of 3 pounds in a day) and instruction on when to call or go to the emergency department exactly.
- Keep every follow-up appointment, date, time, place and phone number exactly.
- Do not add, remove, reorder by importance or soften any instruction. If the original is ambiguous or contradictory (e.g. two different doses), do not resolve it: list it for clinician review.

## Steps

1. **Measure the original.** Report Flesch-Kincaid Grade Level and Flesch Reading Ease. With Python: `pip install textstat`, then `textstat.flesch_kincaid_grade(text)` and `textstat.flesch_reading_ease(text)`. Without a tool, estimate and say it is an estimate (FKGL = 0.39 x words/sentence + 11.8 x syllables/word - 15.59). Measure prose only; exclude tables, drug names and phone numbers, and say so, because drug names inflate scores.
2. **Rewrite** with:
   - second person and active voice ("Take 1 pill each morning"),
   - sentences under 15 words, one idea each,
   - common words ("swelling" not "edema", "heart attack" not "myocardial infarction", "by mouth" not "PO"); spell out every abbreviation (no "BID", "PRN", "q.d."; use "2 times a day", "only when needed"),
   - numerals for numbers and times,
   - headings and bullets, most important actions first within each section.
3. **Structure:**
   1. Why you were in the hospital (1-3 sentences, using the diagnosis words the original uses plus a plain explanation if the original gives one).
   2. Your medicines: a table.
   3. What to do at home (activity, diet, wound care, devices).
   4. Warning signs: when to call your doctor, and when to call 911 or go to the emergency room, as two separate lists.
   5. Follow-up appointments and tests.
   6. Who to call with questions (numbers from the original).
4. **Teach-back questions** (3-5) the nurse asks the patient in their own words, each tied to a key action: e.g. "Tell me how you will take your water pill each day." "What signs would make you call 911?" Avoid yes/no questions such as "Do you understand?".
5. **Measure the rewrite** the same way and report both scores. If the target is not met, simplify further, but never by dropping content.
6. **Content check:** compare original and rewrite line by line for every medication, number, date and warning sign; list them in a check table. Any mismatch is an error to fix before output.

## Output

```
For clinician review before use. Not medical advice.

Readability (prose only): before FKGL <x> / FRE <y>  ->  after FKGL <x> / FRE <y>  (tool: textstat / estimate)

<rewritten instructions, using the structure above>

Your medicines:
| Medicine | How much | When | What it is for (only if stated in original) | Special instructions |

Teach-back questions:
1. ...

Content check:
| Item (medicine, dose, sign, date) | Original | Rewrite | Match |

For clinician review: <phrases that could not be simplified without changing meaning; ambiguities in the original>
```
