---
name: proof-grading-rubric
description: Grades a student's written mathematical proof against a rubric for instructors and teaching assistants - restates the strategy, checks each step, marks the first gap with a counterexample when one exists, separates logical errors from presentation, scores per rubric item and gives paste-ready comments and one hint without rewriting the proof. Use when an instructor or TA says "grade this proof", "make a rubric for this problem", "where is the gap in this proof", "score this homework", or shares student work in a proof-based course.
---

# Proof grading with a rubric

Use when grading proofs in courses such as intro to proofs, discrete math, real analysis, abstract algebra, linear algebra or number theory. The instructor makes the final grade; the output is a recommendation.

## Inputs (ask for anything missing)

- The problem statement exactly as assigned.
- The rubric with point values, or permission to propose one.
- The course level and what students may assume (e.g. "may use the Bolzano-Weierstrass theorem", "first-year: epsilon-delta must be explicit").
- The student's proof (text, LaTeX or a clear scan). Grade anonymously; refer to "the student".

## Steps

1. **Rubric.** If none is given, propose one before grading and ask the instructor to accept or edit it. Shape it by key steps, e.g. for a 10-point proof:
   - Correct setup (definitions unpacked, quantifiers right): 2
   - Key step 1 (e.g. choice of N or delta, base case, construction): 3
   - Key step 2 (e.g. the inequality chain, inductive step): 3
   - Conclusion follows and covers all cases: 1
   - Clarity and correct notation: 1
   Include partial-credit rules (e.g. "correct idea, unjustified step: half the points of that item").
2. **Read the whole proof before scoring.** Restate the student's strategy in one sentence ("Proves by contradiction, assuming a largest prime and building Euclid's number"). If the strategy cannot work, say why.
3. **Check each step** in order:
   - Is it true? Is it justified by the previous lines, an allowed theorem, or a definition?
   - Quantifier order and scope (for every epsilon there exists delta, not the reverse); variables fixed before use.
   - Direction of implication (proving the converse; assuming the conclusion).
   - Cases: all covered (n even/odd, x = 0, empty set, boundary cases).
   - Induction: base case present and correct; inductive hypothesis used as stated; strong vs weak induction declared when needed.
   - Inequalities: each step valid (sign of the multiplier, division by a possibly zero quantity).
4. **Mark the first gap**: the first line where the argument fails or is unjustified. Quote it with its line number or position. When the claim at that line is false, give a concrete counterexample, verified (by hand or a quick computation). If the proof is complete and correct, say so.
5. **Separate errors**: logical errors (false step, missing case, circular argument, wrong direction) vs presentation issues (notation, undefined symbols, missing words such as "let" / "suppose", unclear structure). Score each as the rubric says; do not take logic points for presentation issues.
6. **Score** each rubric item with a one-line reason. Total it.
7. **Feedback**:
   - Never rewrite the proof for the student.
   - One hint toward fixing the first gap (a question or a pointer, not the fix).
   - Two or three short comments the instructor can paste, specific and kind ("Your choice of delta depends on x; the definition of uniform continuity needs delta to work for all x at once.").
8. **Consistency:** when grading several submissions, keep a running list of deductions applied ("missing base case: -2") and apply the same amount each time.

## Output

```
Problem: <short name>   Level: <course>   Grader note: recommendation, final grade by the instructor

Strategy: <one sentence>

| Rubric item | Points | Awarded | Reason |
|...|
Total: <x> / <y>

First gap: line <n>: "<quote>"
  Why it fails: <explanation>
  Counterexample: <if any, verified>
Logical errors: <list or none>
Presentation issues: <list or none>

Hint for the student: <one hint>
Comments to paste:
1. ...
2. ...

Deductions log (for consistency): <rule: points>
```
