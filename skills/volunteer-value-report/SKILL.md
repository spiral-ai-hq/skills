---
name: volunteer-value-report
description: "Turns a volunteer-hours export into reportable figures: totals by program, role and month, the share of program delivery carried by volunteers, an in-kind value at a rate the user chooses and cites, and a clear split between skilled contributed services that accounting standards allow to be recognised (US GAAP ASC 958-605) and general volunteer time that is only disclosed. Use when the user says \"value of volunteer time\", \"volunteer hours report\", \"in-kind volunteer value for our grant report\", \"contributed services\", \"volunteer impact for the annual report\" or \"how much are our volunteers worth\"."
---

# Volunteer value report

Use this when a nonprofit wants to report volunteer contribution in a grant report, annual report or board pack, from its volunteer management export.

**Say once:** "This prepares figures for your finance team; it is not accounting advice. Whether any volunteer time goes into the financial statements is your auditor's or accountant's call."

## Inputs to ask for

1. The hours export (CSV or XLSX from the volunteer system, e.g. Better Impact, Volgistics, Galaxy Digital, Bloomerang Volunteer, a spreadsheet): one row per shift or log with volunteer ID, date, hours, role, program.
2. The reporting period and the programs to report on.
3. The rate to value general volunteer hours, and its source and year. Common choices in the US: the Independent Sector "Value of Volunteer Time" (national or state figure, for the stated year). Elsewhere: the user's own method (e.g. a relevant wage rate). Never pick a rate yourself; if none is given, report hours only and list "valuation rate" as a gap.
4. For skilled services: which roles are professional (accountant, lawyer, nurse, electrician, IT engineer, architect) and the fair value basis (what the organisation would have paid, e.g. a quote or the provider's normal rate).
5. Paid staff hours on the same programs, if the user wants the "share of delivery" figure.
6. The accounting framework: US GAAP, UK Charities SORP (FRS 102), IFRS-based, or other.

## Steps

1. **Load and clean.** Read with pandas (`pd.read_csv` / `pd.read_excel`). Check: dates inside the period, hours > 0 and ≤ 24 per row, no duplicate rows (same volunteer, date, role, hours), roles and programs spelled consistently (normalise case and trim; list the mapping you applied). Rows that fail go to the data-gaps list, not into totals.
2. **Classify each role** as general volunteer time or skilled contributed services.
   - US GAAP (ASC 958-605-25-16): contributed services are recognised only if they (a) create or enhance nonfinancial assets, or (b) require specialised skills, are provided by individuals possessing those skills, and would typically need to be purchased if not provided by donation. ASU 2020-07 requires contributed nonfinancial assets to be presented separately and disclosed.
   - UK Charities SORP (FRS 102): the contribution of general volunteers is not recognised as income in the accounts; it is described in the trustees' annual report. Donated professional services are recognised when the charity would otherwise have purchased them, measured at the value to the charity.
   - Explain the difference to the user in two sentences; a role is "skilled" only if the user confirms all criteria.
3. **Compute totals** with formulas or code the user can rerun: hours by program, by role, by month; unique volunteers (count of distinct IDs); average hours per volunteer.
4. **Share of delivery** (if staff hours given): volunteer hours ÷ (volunteer hours + staff hours) per program, as a percentage.
5. **Value the hours.**
   - General hours × the user's cited rate → "estimated value of volunteer time" (a reporting figure, not a financial statement figure unless the accountant says so).
   - Skilled services × the fair value basis per role → "contributed services meeting recognition criteria (for finance review)".
   - Keep the two figures separate; never add them into one "in-kind" total without labelling each part.
6. **Draft the report paragraph** with the figures, the period, the rate and its source, e.g.: "Between 1 July 2025 and 30 June 2026, 214 volunteers gave 9,860 hours across three programs, delivering 38% of tutoring sessions. Valued at the Independent Sector 2025 national rate, this time is worth an estimated $X." (insert the computed figure, never a made-up one).
7. **List data gaps**: rows excluded and why, roles without a program, volunteers without IDs, months with no logs (possible missing exports).

## Output format

Summary table:

| Program | Volunteers | Hours | % of delivery hours | General hours value (rate, source) | Skilled services value (basis) |
|---|---|---|---|---|---|
| Tutoring | 120 | 5,400 | 38% | computed | — |
| Food bank | 80 | 4,100 | 61% | computed | — |
| Legal clinic | 14 | 360 | 22% | — | computed (attorney rate quote, 2026) |
| **Total** | 214 (unique) | 9,860 | | | |

Also: hours by month (table or chart), hours by role.

Method note (for the report's footnote or the finance team):

```
Period: 2025-07-01 to 2026-06-30. Source: Better Impact export of 2026-07-03, 3,912 rows; 41 excluded (see gaps).
General volunteer time valued at <rate> per hour: Independent Sector, Value of Volunteer Time, <year>, <national/state>.
Skilled services (legal clinic attorneys) meet ASC 958-605-25-16 criteria per <name/role>; valued at <basis>.
General volunteer value is a reporting estimate and is not recognised in the financial statements.
```

Data gaps list (numbered), then the draft paragraph.

## Rules

- Never choose or state a valuation rate the user did not give; never present a value as audited.
- Unique volunteers are counted by ID, not by summing per-program counts (one person can serve in several programs).
- Do not publish volunteer names; use counts.
