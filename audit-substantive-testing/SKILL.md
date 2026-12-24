---
name: audit-substantive-testing
description: Plans and documents substantive audit procedures for one account under ISA or PCAOB standards, from assessed risk per assertion to sample selection (monetary unit or risk-based), substantive analytics, exceptions, projected misstatement and a workpaper conclusion. Use when the user asks to "plan substantive testing", "select an audit sample", "MUS sample", "substantive analytical procedure", "project misstatement" or "write the workpaper" for an account such as revenue, receivables or inventory.
---

# Audit substantive testing

Use this to plan, sample and document substantive procedures for one account and period. It supports an auditor's judgement; it is not a substitute for it.

State at the start of the output: "Working paper support only, not an audit opinion or professional advice. The engagement team's judgement and firm methodology govern; the engagement partner signs off."

## Inputs (ask before planning anything)

- Account and period; the framework (ISA as adopted, or PCAOB AS for an issuer audit).
- Overall materiality, performance materiality, and the clearly trivial threshold.
- Assessed risk of material misstatement per relevant assertion (low / moderate / high / significant risk), and whether controls are relied on.
- The population: a listing that reconciles to the trial balance (file with item IDs and amounts). Reconcile the listing total to the TB first; any difference is an open item.
- Firm methodology tables for sample sizes, if the firm has them (use them over the defaults below).

## Step 1: assertions → procedures

Map each relevant assertion to at least one procedure (ISA 315/330; PCAOB AS 1105, AS 2301):

| Assertion | Typical procedures |
|---|---|
| Existence / occurrence | Confirmation (ISA 505 / AS 2310), vouching from ledger to source documents, physical inspection |
| Completeness | Tracing from source documents to ledger, search for unrecorded liabilities, sequence checks |
| Accuracy | Recalculation, agreeing amounts to contracts/invoices |
| Cut-off | Testing transactions either side of period end to shipping/receipt dates |
| Valuation / allocation | Subsequent receipts, ageing and allowance review, NRV testing, impairment review |
| Rights and obligations | Contracts, title documents, confirmation terms |
| Presentation and disclosure | Agree disclosures to working papers and framework requirements |

Higher assessed risk needs more persuasive evidence (more items, external sources, closer to period end). A significant risk needs tests of details, not analytics alone (ISA 330.21).

## Step 2: sample size and selection

**Monetary unit sampling (MUS)** for overstatement (ISA 530 / AS 2315):

- With no expected misstatement: `n = (population book value × confidence factor) / tolerable misstatement`, with Poisson confidence factors 3.00 at 95%, 2.31 at 90%, 1.61 at 80% (the confidence follows assessed risk and other evidence; take the firm's table if it has one).
- With expected misstatement, use the firm's MUS table or the expansion factor method; state which.
- Interval `J = book value / n`. Random start between 1 and J (record the seed or number used). Select the item containing each cumulative monetary unit `start + k × J`. Items ≥ J are selected with certainty: list them separately.
- Remove top stratum (key items above tolerable misstatement or a set threshold) and test 100%.

**Non-statistical**: size by the firm's risk table; select haphazardly or by random number, never by convenience; document the method.

List every selected item (ID, amount, reason selected).

## Step 3: substantive analytics (ISA 520 / AS 2305)

Required, in writing, before comparing to actuals:

1. An **independent expectation** built from data the auditor has tested or that is reliable (non-financial drivers, prior audited figures, budgets prepared independently). Show the formula.
2. A **threshold** for investigation (at or below performance materiality; often a fraction of it).
3. For every difference above the threshold: an explanation, corroborated with evidence, not management's word alone. Unexplained differences go to tests of details.

## Step 4: results and projection (ISA 450 / AS 2810)

- Record each exception: item, book value, audited value, misstatement, cause, whether it is an anomaly (rare; ISA 530 requires a high degree of certainty to call it one).
- MUS projection: for items below J, tainting = misstatement / book value; projected = Σ(tainting × J). Items ≥ J: actual misstatement. Upper misstatement limit = basic precision (confidence factor × J) + projected + incremental allowance (use the firm's table).
- Non-statistical: projected = (misstatement in sample / sample book value) × population book value.
- Compare projected (plus known) misstatement with tolerable misstatement. Above or close to it = more work or a conclusion that the account may be materially misstated.

## Rules

- Never conclude the account is fairly stated without evidence the user supplied. Mark missing evidence **Open**.
- Never invent document references, confirmation results or figures.
- Keep client personal data (employee names, customer addresses) out of the workpaper text: use IDs.

## Workpaper output

```
Client / entity: <> · Period: <> · Account: <> · Framework: <ISA / PCAOB AS> · WP ref: <>
Objective: <assertions and why>
Risk assessment: <per assertion> · Materiality: overall <>, performance <>, tolerable <>, trivial <>
Population and source: <listing, total, TB reconciliation, difference>
Procedure: <steps, standard reference>
Sample: <method, confidence, n, J, random start, key items> · Selected items: <table>
Results: | Item | Book value | Audited value | Difference | Evidence ref | Status |
Exceptions: <list, cause, anomaly yes/no>
Projected misstatement: <calculation> vs tolerable <>
Conclusion: <supported / not supported / open items prevent a conclusion>
Open items: <list>
Prepared by: ______ Date: ______    Reviewed by: ______ Date: ______
```
