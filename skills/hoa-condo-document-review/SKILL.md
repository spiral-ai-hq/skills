---
name: hoa-condo-document-review
description: "Reads a condo or HOA resale packet (budget, reserve study, minutes, CC&Rs, bylaws, rules) and pulls out what a buyer or investor needs before the review period ends: reserve funding against the study, special assessments, litigation, insurance changes, rental and short-term rental limits, with a red-amber-green table quoting each clause and page, and questions for the manager. Use when the user asks to \"review HOA documents\", \"condo resale packet\", \"is this HOA healthy\", \"can I rent this condo\" or \"check the reserve study\"."
---

# HOA / condo document review

Use this when a buyer or investor has a resale or estoppel packet and a limited review period. It finds facts and quotes them; it does not judge whether to buy.

Note in the output: "Information summary, not legal or financial advice; for contract rights during the review period, ask your agent or a real estate attorney."

## Inputs

- The packet files: current budget, most recent reserve study (and its date), last 12 to 24 months of board minutes, CC&Rs / declaration, bylaws, rules and regulations, resale certificate or estoppel letter, insurance certificate/summary, financial statements, any amendments.
- The buyer's plan: live in, long-term rental, or short-term rental (and the expected rental term).
- The review deadline from the purchase contract, if known.

List any document missing; a missing reserve study or minutes is itself a finding.

## Step 1: reserves

- From the reserve study: date, type (full with site visit, update with/without site visit), recommended reserve balance or "fully funded balance", the study's **own** percent funded figure, and the recommended annual contribution.
- From the budget/financials: the current reserve balance (with its as-of date) and the budgeted reserve contribution.
- Compare: actual balance vs the study's recommended level; budgeted contribution vs the study's recommended contribution. Quote the study's percent funded; do not compute your own unless the study gives none (then show the formula: balance ÷ fully funded balance).
- Context for the user (cite as convention, not a rule): many reserve specialists describe under 30% funded as weak and over 70% as strong; Fannie Mae's condo project review requires the budget to allocate at least 10% to replacement reserves for many loans (Selling Guide, condo project eligibility). Lenders' rules can affect financing: tell the user to ask their lender.
- Study age: flag if older than 3 years or if it predates major work found in the minutes.

## Step 2: minutes (last 12 to 24 months)

Search each set of minutes for, and quote with date and page:

- Special assessments (proposed, approved, amounts per unit, due dates)
- Litigation (by or against the association), insurance claims
- Insurance changes: premium increases, carrier non-renewal, higher deductibles, coverage gaps
- Major repairs or deferred maintenance (roofs, structural, balconies, elevators, plumbing), engineering reports, inspections required by state law where applicable
- Dues increases, budget shortfalls, loans taken by the association, delinquency rates
- Management company changes, board turnover

## Step 3: use restrictions (quote clause and page)

- Rental caps (number or percent of units that may be leased; waitlists)
- Minimum lease term; short-term rental bans or limits; registration requirements
- Owner-occupancy requirements or right of first refusal
- Pets (number, size, breed), parking (assigned spaces, guest rules, vehicle types), renovation and flooring rules, business use

Match each to the buyer's plan: if the plan is short-term rental and there is a ban, that is red.

## Rating rules

- **Red**: blocks the buyer's plan, an approved special assessment, active litigation affecting the building, reserves far below the study with no plan, insurance non-renewal.
- **Amber**: proposed assessment, study older than 3 years, contribution below the study's recommendation, pending major repairs, missing documents.
- **Green**: no issue found in the documents provided (say "in the documents provided").

Never call the HOA "healthy" or "unhealthy" without the numbers behind each rating. Never invent a figure or a clause; if a document is unreadable, say so.

## Output

```
# HOA/condo review · <association> · unit <ID> · buyer plan: <> · review deadline: <date or unknown>

| Topic | Rating | Finding (numbers) | Source (document, page / date) |
| Reserves | | balance <> vs study <> (<x>% funded per study, dated <>) | |
| Reserve contribution | | | |
| Special assessments | | | |
| Litigation / claims | | | |
| Insurance | | | |
| Major repairs | | | |
| Rental rules vs plan | | "<quote>" | |
| Pets / parking | | | |
| Missing documents | | | |

Five questions for the HOA manager:
1. ...

Information summary, not legal or financial advice; for contract rights during the review period, ask your agent or a real estate attorney.
```
