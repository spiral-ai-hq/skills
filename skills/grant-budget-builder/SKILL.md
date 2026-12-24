---
name: grant-budget-builder
description: Builds a grant budget spreadsheet (XLSX with live formulas) and a budget narrative that agree line for line, from staff FTE, salaries, fringe, contractors, travel, supplies, equipment, match and an indirect rate the user states, then reconciles totals against the funder's limit. Use when the user says "grant budget", "budget justification", "budget narrative", "indirect costs for this proposal", "cost share/match", "federal grant budget SF-424A" or "foundation proposal budget".
---

# Grant budget builder

Use this when a nonprofit or research team is writing a grant proposal and needs the budget and its narrative (budget justification) to match exactly.

**Say once:** "This is a drafting aid, not financial or legal advice. Your finance lead and the funder's program officer have the final word on allowable costs and rates."

## Inputs to ask for

Ask in one message for what is missing:

1. The funder and its budget template or category list (federal US funders usually follow SF-424A object classes: Personnel, Fringe Benefits, Travel, Equipment, Supplies, Contractual, Construction, Other, Indirect Charges). If the funder supplied a template, use its rows and order.
2. Grant period (start and end dates) and whether the budget is per year or total; number of budget years.
3. The amount requested and the funder's maximum.
4. Any match or cost-share requirement (percentage of what, cash or in-kind).
5. Staff: role, name or "TBH" (to be hired), annual salary, FTE on the project, months, annual raise assumption if multi-year.
6. Fringe rate(s) and what they cover.
7. Contractors and consultants (rate basis and quantity), travel (trips, people, days, cost basis), supplies, equipment (unit cost, quantity), participant support, subawards.
8. Indirect costs: the user's negotiated indirect cost rate agreement (rate, base such as MTDC, and effective dates), the funder's own cap, or a de minimis election under 2 CFR 200.414(f) for US federal awards that they confirm applies. If none is stated, leave the rate cell empty and flagged; never pick one.

## Steps

1. **Set up the workbook** with three sheets:
   - `Inputs`: every assumption in its own labelled cell (salaries, FTE, months, fringe rate, indirect rate, mileage or per diem basis, raise %). Units in the label. Source in the next column.
   - `Budget`: one row per line item, one column per year plus Total, all formulas referencing `Inputs`.
   - `Narrative check`: the totals the narrative quotes, each a formula pointing at `Budget`.
2. **Write every line as a formula, never a typed number.** For example:
   - Personnel: `=Inputs!C5*Inputs!D5*Inputs!E5/12` (salary × FTE × months ÷ 12).
   - Year 2 salary with raise: `=Inputs!C5*(1+Inputs!$C$20)`.
   - Fringe: `=Budget!C8*Inputs!$C$15` (personnel × fringe rate).
   - Travel: trips × travellers × (fare + nights × lodging + days × per diem).
   - Indirect: rate × the base the agreement names. For MTDC, build a separate `MTDC base` row that excludes what the definition in 2 CFR 200.1 excludes (e.g. equipment, participant support costs, rent, and subaward amounts above the cap in that definition) and apply the rate to it.
3. **Separate request and match.** Use two column groups: Requested from funder, Match (cash), Match (in-kind), Total project. The match must meet the requirement as the funder defines it (share of total project cost vs share of the request — ask which).
4. **Generate the file.** With Python and openpyxl, write formulas as strings (`ws["C8"] = "=Inputs!C5*Inputs!D5*Inputs!E5/12"`), set currency number formats, freeze the header row and bold the totals. Formulas are only calculated when opened: open it in Excel or LibreOffice to check, or recalculate headlessly with `soffice --headless --convert-to xlsx --outdir out budget.xlsx` and read values with openpyxl `load_workbook(..., data_only=True)`.
5. **Draft the narrative from the same cells.** One paragraph per category, in the funder's category order. Each line states the item, its purpose for the project, and the basis of the figure (e.g. "Program Coordinator (TBH), 1.0 FTE for 12 months at the annual salary in Inputs row 5, based on the organisation's salary scale"). Quote figures exactly as the spreadsheet computes them, rounded the same way.
6. **Reconcile** and show the result:
   - Every narrative figure equals its spreadsheet cell.
   - Category totals sum to the grand total; years sum to the total column.
   - Request ≤ funder maximum.
   - Match meets the requirement and is shown separately from the request.
   - Indirect uses the stated rate and base and falls within the agreement's effective dates, and within any funder cap.
   - No line is unallowable under the funder's rules the user gave (e.g. many funders exclude alcohol, entertainment, lobbying, fundraising costs; for US federal awards see 2 CFR 200 Subpart E). Flag doubts; do not decide.
7. **List every assumption** the user must confirm.

## Output format

1. `grant-budget.xlsx` with `Inputs`, `Budget`, `Narrative check`.
2. The budget narrative (Markdown or DOCX on request), headed by category.
3. Reconciliation table:

| Check | Spreadsheet | Narrative / requirement | Status |
|---|---|---|---|
| Total requested | =Budget!H40 | Same figure in narrative §Summary | ✅ match |
| Request ≤ funder max | value | funder max | ✅ / ❌ |
| Match ≥ required | value | requirement | ✅ / ❌ |
| Indirect rate | Inputs!C18 | NICRA rate and base, dates | ⚠ rate not supplied |

4. Assumptions to confirm (numbered): salary sources, fringe composition, raise %, travel basis, quotes for equipment, match sources and whether they are committed in writing.

## Rules

- Never invent salaries, rates, per diem figures or funder limits; an unknown is an empty input cell highlighted yellow and listed.
- Never present a pasted number where a formula belongs.
- The narrative and spreadsheet must change together; after any edit, re-run the reconciliation.
