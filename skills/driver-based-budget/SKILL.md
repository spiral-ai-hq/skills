---
name: driver-based-budget
description: Builds a driver-based annual budget in a spreadsheet, where revenue and costs are calculated from drivers such as volume, price, headcount, salary rates, churn and unit costs, with base, upside and downside scenarios and built-in integrity checks. Use when a user asks to build next year's budget, an operating plan, an FP&A model, a headcount plan, a revenue build, scenario or sensitivity analysis, or to convert a line-item budget in Excel or Google Sheets into a driver model.
---

# Driver-Based Budget

Builds next year's budget from a small set of business drivers, so changing an assumption flows through the whole plan.

This is a modeling aid, not financial advice. Budgets that go to a board, lender or investor should be reviewed by the company's finance lead or a qualified accountant.

## When to use

- Annual or rolling budget built from volumes, prices, headcount and rates.
- Turning a hard-coded line-item budget into one driven by assumptions.
- Adding scenarios (base, upside, downside) and sensitivities.

## When not to use

- Statutory accounts, tax returns or audited figures.
- Detailed cash management for a single month; use a 13-week cash flow model.

## Before you start

Ask for:

1. Prior-year actuals by month and account (P&L at least; balance sheet if cash matters).
2. The chart of accounts or the P&L line structure the budget must report in.
3. The main drivers per revenue line (customers, units, price, churn, conversion) and per cost line (headcount, salary, benefits load, vendor contracts, unit costs).
4. Hiring plan: role, department, start month, salary. Keep names out; use role IDs. Salary data is personal: keep it in the local file only and do not paste it into third-party tools.
5. Budget period, currency, fiscal year start, and whether the output is monthly or quarterly.
6. Which spreadsheet tool (Excel or Google Sheets) and any company template.

## Workflow

### 1. Lay out the workbook

Use separate tabs and keep one direction of flow:

| Tab | Content |
|---|---|
| `Inputs` | All drivers and assumptions, by scenario. Inputs only, colored blue. |
| `Actuals` | Prior-year data, pasted as values. |
| `Revenue` | Revenue build by line, by month. |
| `Headcount` | One row per role: dept, start month, salary, load, monthly cost. |
| `Opex` | Non-people costs by account. |
| `P&L` | Summary in the chart of accounts. |
| `Checks` | Integrity tests, all must show TRUE or 0. |

Rules: no hard-coded numbers inside formulas; every number lives once on `Inputs`; formulas are consistent across a row.

### 2. Scenarios

Put base, upside and downside values side by side on `Inputs` and pick with one selector cell:

```
Inputs!C2  = "Base"            (data validation list: Base, Upside, Downside)
Live price = CHOOSE(MATCH($C$2, {"Base","Upside","Downside"}, 0), D10, E10, F10)
```

Or use `INDEX(D10:F10, MATCH($C$2, $D$9:$F$9, 0))`. Every calculation tab reads only the live column.

### 3. Revenue build

Pick the formula that matches the business:

- Units: `revenue = units x price`, with units from capacity, pipeline or prior year x growth.
- Subscriptions: `ending customers = opening + new - churned`; `churned = opening x monthly churn`; `revenue = average customers x ARPU`.
- Services: `revenue = billable headcount x utilization x hours x rate`.

Apply seasonality from prior-year monthly shares when the business is seasonal.

### 4. Headcount and people costs

- One row per existing or planned role. Monthly cost = salary / 12 x (1 + benefits and payroll-tax load) x active flag.
- Active flag: `=IF(AND(month >= start, OR(end = "", month <= end)), 1, 0)`.
- Apply raises from the raise month. Payroll tax rates and caps vary by country and year; ask the user for them or tell them to confirm with payroll.

### 5. Other costs

- Variable costs as a rate of a driver (payment fees as % of revenue, hosting per active user, COGS per unit).
- Fixed costs from contracts (rent, software) by month.
- Step costs tied to headcount (laptops, seats, office space per employee).

### 6. P&L and bridge

- Map every line to the chart of accounts with a lookup on an account mapping table.
- Add a bridge from prior-year actuals to budget: volume effect, price effect, headcount effect, other.

### 7. Sensitivities

Show the effect on revenue, gross margin and operating income of a change in each key driver (for example price +/-5%, churn +/-1 point). Use a data table (Excel: What-If Analysis > Data Table) or a copied block with flexed inputs.

## Checks

On the `Checks` tab, test at least:

- P&L total equals the sum of the detail tabs, for every month.
- Annual total equals the sum of the 12 months.
- Headcount count by month equals the roster count.
- No `#REF!`, `#N/A` or `#DIV/0!` anywhere: `=SUMPRODUCT(--ISERROR(range))=0`.
- Scenario switch changes the output (spot check Base vs Downside).
- If a balance sheet is modeled: assets = liabilities + equity each month.

## Common mistakes

- Mixing annual and monthly rates (dividing churn by 12 is not the same as a monthly churn rate).
- Growth applied twice: once in volume and again in price.
- Hard-coded overrides inside formulas that do not move with scenarios.
- Hires starting in month 1 by default, which overstates cost.
- Forgetting the load on salaries, or applying it to bonus and commission without checking.

## Output

- The workbook with the tabs above, inputs clearly marked.
- A one-page summary: key drivers, scenario results (revenue, gross margin, operating income, ending headcount), main risks.
- A list of assumptions that need sign-off from the finance owner.
