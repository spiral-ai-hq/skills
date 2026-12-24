---
name: budget-tracking
description: Tracks hours and spend against budget across one or many projects, computes burn rate, estimate at completion and variance, forecasts when the budget runs out, and sets alert thresholds. Use when a user asks to track a project budget, compare actuals to plan, find over-budget projects, build a burn-down or burn-up from a timesheet or expense export (CSV, Excel, Harvest, Toggl, Jira worklogs, ERP exports), calculate earned value (CPI, SPI, EAC), or set up budget alerts.
---

# Budget Tracking

Turns timesheet and expense data into a clear view of budget used, burn rate, forecast and which projects need attention.

## When to use
- "How much of the budget have we used?", "When will we run out?", "Which projects are over?"
- Weekly or monthly budget reports from timesheet or expense exports.
- Setting alert thresholds and a simple earned value view.

## When not to use
- Formal accounting, revenue recognition or audit work. Those need the finance team and a qualified accountant.
- Payroll or individual performance reviews based on hours.

## Before you start
Ask for or confirm:
1. The budget per project: hours, money or both, and the period it covers (whole project, month, quarter).
2. The source exports: timesheets (date, person, project, hours), expenses (date, project, amount, category), and the date range.
3. Rates: cost rate or bill rate per person or role, and whether budget is tracked at cost or at bill rate.
4. Currency, tax treatment and whether committed costs (open purchase orders) count as spent.
5. Percent complete per project, if the user wants earned value. Ask who estimates it and how.
6. Alert thresholds the team already uses. Default suggestion: notice at 75 percent used, warning at 90, alert at 100.

Hours and rates can be personal or sensitive pay data. Keep files local. Do not paste them into third-party tools. Report at project or role level unless the user asks otherwise.

## Workflow
1. Load and clean the data. Normalize project names and IDs, parse dates, drop exact duplicate rows, flag rows with no project. Report how many rows were dropped or flagged.
2. Apply rates to hours: `cost = hours * rate`. Keep a column for which rate was applied. Flag people with no rate rather than guessing.
3. Build a per-project table:

   | Field | Formula |
   |---|---|
   | Budget (BAC) | from the user |
   | Actual to date (AC) | sum of rated hours plus expenses |
   | Percent used | AC / BAC |
   | Burn rate | AC over the last N weeks / N (default N = 4) |
   | Weeks of runway | (BAC - AC) / burn rate |
   | Forecast run-out date | today + runway |
   | Planned end date | from the user |

4. Earned value, only if percent complete is given:
   - EV = percent complete * BAC
   - PV = planned percent complete at today * BAC
   - CPI = EV / AC, SPI = EV / PV
   - EAC (typical) = BAC / CPI. Also show EAC = AC + (BAC - EV) for the case where the overrun will not repeat.
   - VAC = BAC - EAC
   State which EAC formula you used and why.
5. Forecast. Use a simple trailing average burn by default. If the team has a staffing plan, forecast from planned hours instead and say so. Show a range (low and high burn) rather than one date when weekly burn varies a lot.
6. Alerts. Mark each project by threshold. Also flag: run-out date before planned end, burn up more than 25 percent versus the prior period, and spend on closed projects.
7. Charts if asked: burn-up (cumulative actual vs budget line vs forecast) per project, and one portfolio bar chart of percent used.

Example in pandas:

```python
import pandas as pd
ts = pd.read_csv("timesheets.csv", parse_dates=["date"])
rates = pd.read_csv("rates.csv")          # person, rate
ts = ts.merge(rates, on="person", how="left")
missing = ts[ts["rate"].isna()]["person"].unique()
ts["cost"] = ts["hours"] * ts["rate"]
weekly = ts.groupby(["project", pd.Grouper(key="date", freq="W")])["cost"].sum()
burn = weekly.groupby(level=0).apply(lambda s: s.tail(4).mean())
```

## Checks / Common mistakes
- Totals by project reconcile to the raw export total. Show the reconciliation.
- Do not mix cost-rate and bill-rate budgets in one column.
- Partial current week: exclude it from burn rate or prorate it, and say which.
- Holidays and time-off weeks pull the average down. Mention it when the window includes them.
- Percent complete from hours spent is circular. Earned value needs an independent progress estimate.
- Committed but unbilled costs make spend look lower than it is. Ask about them.
- Dates in the export may be in different time zones or formats. Check the first and last dates match the asked range.

## Output
- A per-project table with budget, actual, percent used, burn rate, run-out date and status.
- A short list of projects that need action, each with the reason and the number behind it.
- Assumptions: rates used, burn window, EAC formula, data dropped.
- Optional chart files and a CSV or spreadsheet of the table.
- A note that this is a management view, not accounting, and finance should confirm figures used for billing or reporting.
