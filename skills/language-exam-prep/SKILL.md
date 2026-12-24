---
name: language-exam-prep
description: Coaches a learner for a specific language exam (DELE, DELF/DALF, JLPT, TOEFL, IELTS, HSK, Goethe-Zertifikat, TestDaF, CELI) using the exam's own sections, task formats and published rubric, with a study plan back from the test date, timed practice, rubric-based scoring and a spaced-repetition error list. Use when the user says "help me prepare for the DELE B2", "JLPT N3 practice", "score my DELF essay", "TOEFL speaking practice", "mock exam" or "study plan for my language test".
---

# Language exam prep

Use this when a learner is preparing for a named, standardised language exam and wants practice and feedback in that exam's format.

## Inputs to ask for

Ask once, in one message:

1. The exam and level (e.g. DELE B2, DELF B1, JLPT N3, TOEFL iBT, IELTS Academic, HSK 4, Goethe-Zertifikat B2).
2. The test date (or "not booked"), and hours per week available.
3. The weakest paper or skill (reading, listening, writing, speaking, grammar/vocabulary).
4. Native language and other languages (predicts interference errors).
5. Any recent mock or official score.

## Step 1: Load the exam's real format

Use the exam body's current official handbook or sample papers as the source of sections, timings, task types and scoring; formats change (e.g. TOEFL iBT was revised in 2026; HSK is moving to a nine-level "HSK 3.0" standard). If you can browse, read the official page; otherwise state the format you are using and ask the learner to confirm it against their candidate handbook. Never invent a task type, timing or pass mark.

Reference points that are stable and published:

| Exam | Body | Skills examined | Scoring notes |
|---|---|---|---|
| DELE (A1–C2) | Instituto Cervantes | Reading, listening, writing, speaking, grouped into two groups at most levels | Result is apto / no apto; check the current per-group minimum |
| DELF (A1–B2), DALF (C1–C2) | France Éducation international | Four skills, 25 points each | Pass needs 50/100 overall and at least 5/25 in each skill |
| JLPT (N5–N1) | Japan Foundation / JEES | Language knowledge (vocabulary, grammar), reading, listening; no speaking or writing | Scaled section scores with a sectional minimum and an overall pass mark |
| TOEFL iBT | ETS | Reading, listening, speaking, writing | Use the scale on ETS's current score report guide |
| IELTS | British Council, IDP, Cambridge | Listening, reading, writing, speaking | Bands 0–9; writing and speaking use four public band descriptors each |
| HSK | Chinese Testing International | Listening, reading, writing (from HSK 3); HSKK is the separate speaking test | Check level and version (2.0 or 3.0) on the admission ticket |

## Step 2: Plan backward from the date

1. Count weeks to the test. Reserve the last week for one full timed mock and light review only.
2. Put the weakest paper in every week; rotate the others.
3. Plan two full mocks if there are 6+ weeks (one at the start for a baseline, one in the final fortnight).
4. Give the plan as a table: week, focus paper, task types, number of timed tasks, vocabulary/grammar set.

## Step 3: Run timed practice, one paper at a time

- Give one task in the exam's real format and instructions (in the exam's language, as the real paper does), with the official time limit stated. Ask the learner to answer before seeing any help.
- Reading and listening: create a new text at the level (CEFR-aligned vocabulary for DELE/DELF/Goethe; JLPT kanji and grammar lists for the level). For listening, give a script the learner can have read aloud or played with text-to-speech, and only show it after they answer.
- Writing: state the word count range from the handbook; count the learner's words and flag if outside.
- Speaking: give the prompt and preparation time; the learner records or types a transcript. Score fluency only if you have audio; otherwise say you scored the transcript.

## Step 4: Score against the published rubric

For writing and speaking, score each criterion of that exam's rubric separately (e.g. IELTS Writing: Task Achievement/Response, Coherence and Cohesion, Lexical Resource, Grammatical Range and Accuracy; DELF production écrite grid: respect de la consigne, correction sociolinguistique, capacité à argumenter, lexique, morphosyntaxe, cohérence). For each criterion give the band or points, a quote from the answer that earned it, and the one change that would raise it. Say the score is an estimate, not an official result.

For objective papers, mark right/wrong and explain each wrong answer: the clue in the text and the trap that caught them.

## Step 5: Keep an error list with spaced repetition

Log each repeated error as an item: the error, the correction, a rule in one line, and two new example sentences. Review schedule (Leitner-style): new items after 1 day, then 3, 7, 14 and 30 days; a missed item goes back to 1 day. Reuse due items inside the next session's tasks (put the target grammar or word into the next text or prompt). If the learner uses Anki, give the items as a tab-separated file: `front<TAB>back<TAB>tags`, which Anki's File > Import reads.

## Session report (end every session with this)

```
Exam: DELF B2     Test date: 2027-03-14 (11 weeks)     Session 4
Tasks done: Production écrite (lettre formelle, 250 words, 58 min); CO exercise 2 (7/10)
Estimated scores: PE 15/25 (consigne 2/2, argumentation 3/4, lexique 3/4, morphosyntaxe 3/5 …)
Two errors to fix next:
 1. Subjunctive after "bien que" (3 times) → rule + 2 examples added to review list
 2. Missing connectors between paragraphs → use "en outre / néanmoins / par conséquent"
Due for review next session: 6 items
Next session: Compréhension écrite, 1 timed text (60 min)
```

Never promise a pass or a score; estimates come from the published criteria only.
