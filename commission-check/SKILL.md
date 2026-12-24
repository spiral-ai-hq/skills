---
name: commission-check
description: Reads a sales compensation plan and checks a commission or payout statement line by line, recomputing attainment, rates, tiers, accelerators, caps, splits, SPIFs, draws, clawbacks and timing rules, and lists each discrepancy with the plan clause and the numbers behind it. Use when a user asks to check their commission statement, verify a payout, understand their comp plan, find missing deals in a commission report, or prepare a dispute to sales ops or finance.
---

# Commission Check

Recompute a commission statement from the plan's own rules and show exactly where the numbers differ.

## When to use
- A rep or manager thinks a payout is wrong or wants to understand it.
- Before signing a new plan, to model what payouts look like.

## When not to use
- Deciding a legal dispute or a wage claim. Wage and commission rules differ by country and state; those questions need an employment lawyer or the relevant labor agency. This check is not legal or tax advice.

## Before you start
Ask for:
1. The comp plan document and any plan amendments, quota letter or SPIF announcements for the period.
2. The payout statement and its period.
3. The user's own deal list: closed deals with dates, amounts, product lines, splits and payment status.
4. Base and on-target earnings only if the plan needs them for the math.

This is personal pay data. Keep files local. Do not paste them into third-party tools.

## Workflow
1. Extract the plan rules into a table, each with its clause reference:
   - Crediting event: booking, signature, invoice, or cash received.
   - Measure: ACV, TCV, first-year value, margin, units.
   - Quota and period (monthly, quarterly, annual) and whether attainment is cumulative.
   - Rate or tiers, and whether tier rates apply to the whole amount or only the part inside each tier (marginal).
   - Accelerators and decelerators, thresholds, caps.
   - Splits and overlays.
   - Product or deal-type multipliers, new versus renewal versus expansion.
   - SPIFs and bonuses.
   - Draw: recoverable or non-recoverable, and how it is recovered.
   - Clawback and holdback rules: triggers and time windows.
   - Payment timing and true-up rules.
   Mark anything ambiguous. Do not resolve ambiguity silently.
2. Match deals. Compare the user's deal list with deals on the statement. List deals missing, extra, or with different amounts, dates or split percentages.
3. Recompute per deal: credited amount x split x rate (or tier math) x multipliers. Then period totals, attainment, accelerators, caps, draws and clawbacks.

   Tier math example, marginal tiers:

   ```
   Quota Q, credited C = 1.2 x Q (120% attainment)
   Tier 1 (0-100%):   Q x rate1
   Tier 2 (100-120%): (C - Q) x rate2
   Payout = sum of tiers
   ```
   Use the user's actual rates from the plan.
4. Build a line-by-line comparison:

   | Line | Statement value | Recomputed | Difference | Plan clause | Likely cause |
   |---|---|---|---|---|---|

5. Explain each difference in one sentence, and label it: likely error, timing (will true up later), or ambiguous plan language.
6. Draft a short, neutral message to sales ops or the comp team listing each item with evidence, and asking for the calculation behind it.

## Checks / Common mistakes
- Check the crediting event. A deal closed in the period may not be credited until invoiced or paid.
- Cumulative attainment changes which tier a deal falls in. Order deals by credit date.
- Currency conversions: find which rate and date the plan uses.
- Splits must add to 100 percent unless the plan says overlays double-credit.
- Retroactive accelerators can change earlier periods' payouts. Check true-up lines.
- Recompute every total yourself; do not copy subtotals from the statement.
- State assumptions plainly. The final answer on plan interpretation is the company's comp team, and legal questions go to a qualified employment lawyer.

## Output
- The plan rules table with clause references and ambiguities.
- The comparison table and total difference.
- A list of items to raise, with evidence.
- A draft message to sales ops or finance.
