---
name: excel-market-model
description: "Builds a market sizing model in Excel with live formulas: an inputs sheet with sources, top-down and bottom-up calculation sheets, a reconciliation of the two methods, a scenario switch and a sensitivity grid, then checks for hardcoded numbers and broken references. Use when the user asks to \"size the market\", \"build a TAM SAM SOM model\", \"market model in Excel\", \"top-down and bottom-up sizing\" or \"make a market sizing spreadsheet the client can change\"."
---

# Excel market model

Use this to build a market sizing workbook that a client team can audit and change: every number is either a sourced input or a live formula.

## Inputs (ask first)

- Market definition: what is sold, to whom, which spend counts (and what is excluded).
- Geography, segments (customer type, product, channel), years (e.g. 2025 actual to 2030 forecast), currency (ISO 4217) and whether nominal or real.
- The two methods: top-down (total spend × shares) and bottom-up (units × penetration × frequency × value).
- Input values with sources (report, survey, government statistics, expert calls), or permission to leave cells as clearly marked placeholders for the team to fill. Never invent a figure; an input without a source is labelled "assumption — team to confirm".
- Reconciliation threshold (default: flag if methods differ by more than 15% in the base year).

## Workbook layout

1. **Cover**: title, market definition, scope, version, date, colour legend.
2. **Inputs**: one row per input: name, segment, year, value, unit, source, source date, note. Blue font for inputs. Scenario columns Low / Base / High where an input varies by scenario, and a cell `Scenario` (data validation list: Low, Base, High). A `Selected` column uses `=INDEX(D5:F5, MATCH(Scenario, $D$4:$F$4, 0))`.
3. **TopDown**: total relevant spend → share by segment → addressable share → market size per segment and year. Black font formulas only.
4. **BottomUp**: units (e.g. number of firms) × penetration × purchase frequency × value per unit, per segment and year.
5. **Reconciliation**: both methods side by side per segment for the base year; difference and % difference; flag `=IF(ABS(diff%)>Threshold,"CHECK","OK")`.
6. **Sensitivity**: grid on the two most uncertain inputs (ask the user, or pick those with the widest Low–High range and say so).
7. **Summary**: market size by segment and year for the selected scenario, CAGR `=(end/start)^(1/(years))-1`, a chart.

Use named ranges for key inputs (`Threshold`, `Scenario`, `Units_SMB`) so formulas read clearly.

## Build rules

- Every calculated cell is a live formula pointing to Inputs (or to other calculation cells). Never paste a value computed in Python or by hand into a calculation sheet.
- One formula per row, copied across years; no mid-row formula changes.
- Units in a column next to each row; currency and scale (thousands, millions) in headers.
- Growth: `=prior_year × (1 + growth_input)`, with growth on Inputs.
- **Sensitivity grid**: build with explicit formulas, not Excel's What-If Data Table (most libraries cannot create one and it only calculates in Excel). Row headers are values of input 1, column headers values of input 2 (e.g. base −20%, −10%, base, +10%, +20%, as formulas off the base input).
  - If the output is a pure product of the chain (bottom-up: units × penetration × frequency × value), each grid cell is `=Output_Base * (row_header / Input1_Base) * (col_header / Input2_Base)`. Check it by recomputing one corner cell through the full chain.
  - If the inputs enter non-multiplicatively (sums across segments with different inputs, growth over years), add a `SensCalc` sheet that repeats the compact calculation chain once per grid cell (one column per cell, reading that cell's two header values), and point each grid cell at its column's result.

Write with Python `openpyxl` (formulas as strings, e.g. `ws["C5"] = "=Inputs!E7*Inputs!E8"`) or the xlsx skill if available.

## Checks before handing over

1. **Recalculate**: openpyxl does not compute formulas. Recalculate with LibreOffice headless: `soffice --headless --convert-to xlsx --outdir checked/ model.xlsx`, then load `checked/model.xlsx` with `openpyxl.load_workbook(path, data_only=True)` to read values. If LibreOffice is not installed, tell the user to open the file in Excel and press Ctrl+Alt+F9 before trusting values, and do the checks below on formulas only.
2. **No hardcodes**: scan every cell on calculation sheets; any numeric constant (not a formula) is an error, except row/column labels and years. Also flag formulas containing literal numbers other than 0, 1, 100 or the years (e.g. `=B5*1.07`).
3. **No errors**: no `#REF!`, `#DIV/0!`, `#VALUE!`, `#NAME?`, `#N/A` in computed values.
4. **Totals foot**: segment sums equal the total row for every year; Summary equals TopDown/BottomUp outputs for the selected scenario.
5. **Scenario switch works**: set Scenario to Low, Base, High in turn (recalculate each) and check outputs move in the expected direction.
6. **Every input has a source or the assumption label.**

## Output

- The `.xlsx` file.
- A short note:

```
Market model: <market>, <geography>, <years>, <currency, nominal/real>
Base-year size: top-down <>, bottom-up <>, difference <x>% (<OK/CHECK>)
Scenario range (final year): Low <> · Base <> · High <>
Most sensitive inputs: <input 1>, <input 2>
Checks: hardcodes 0 · errors 0 · totals foot ✓ · scenario switch ✓ (or what failed)
Inputs needing confirmation: <list>
```
