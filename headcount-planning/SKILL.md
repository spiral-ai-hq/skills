---
name: headcount-planning
description: Builds a hiring plan model in a spreadsheet or Python - roles by team and level, planned start dates, fully loaded cost per hire (salary plus benefits, payroll taxes, equipment and recruiting cost assumptions supplied by finance), monthly cost by fiscal period, productivity ramp time, attrition and backfills, and base, conservative and aggressive scenarios checked against a budget. Use when an engineering manager or leader asks for a headcount plan, hiring plan, workforce plan, loaded cost model, budget vs hiring scenarios, or what they can afford to hire this year.
---

# Headcount Planning

Model a hiring plan month by month so a leader can see cost against budget and capacity over time, and compare scenarios.

## When to use

- Annual or quarterly planning: how many people, which roles, when.
- Testing what happens if hiring slips, budgets are cut, or attrition rises.

## When not to use

- Setting individual salaries or offers.
- Final budget approval: the numbers need review and sign-off by finance and HR. This model is a planning aid, not financial advice.

## Before you start

Ask for, and do not invent:
- The budget for the period and how it is expressed (annual total, per quarter, fiscal year start month).
- Salary bands or average base cost per role and level, and the location of each role. Finance or HR provides these; never guess market pay.
- Load factors from finance: benefits, payroll taxes, equipment, software, recruiting fees, as a percentage or fixed amount per hire.
- Current team: headcount by role, open requisitions, known departures.
- Assumptions to agree on: time to hire, ramp time to full productivity, expected attrition.
Compensation data is confidential. Keep the model local or in the company's approved spreadsheet tool, and share it only with people who should see it.

## Model structure

One sheet (or DataFrame) per part:

1. **Inputs:** budget, fiscal year start, load factors, ramp months, attrition rate, time to fill. One cell per assumption, labeled, with source and date.
2. **Roles:** one row per planned hire:
   ```
   id | team | role | level | location | base_annual | planned_start | type (new, backfill) | priority | scenario_tags
   ```
3. **Monthly cost:** for each role and month:
   ```
   loaded_annual  = base_annual * (1 + benefits_pct + tax_pct) + fixed_annual_costs
   monthly_cost   = loaded_annual / 12, starting in the start month
   one_time_costs = recruiting + equipment, in the start month
   ```
   Pro-rate the first month by start day if finance does.
4. **Capacity:** effective FTE per month with ramp. A linear ramp over `ramp_months`:
   ```
   effective_fte = min(1, months_since_start / ramp_months)
   ```
5. **Summary:** monthly and cumulative cost vs budget, headcount at period end, effective FTE, per team and total.

## Workflow

1. Build the inputs and roles tables from what the user provides.
2. Compute monthly cost and effective FTE. In Python:
   ```python
   import pandas as pd
   months = pd.period_range("2027-01", "2027-12", freq="M")
   rows = []
   for r in roles.itertuples():
       start = pd.Period(r.planned_start, freq="M")
       loaded = r.base_annual * (1 + benefits_pct + tax_pct) + fixed_annual
       for m in months:
           if m < start:
               continue
           k = (m - start).n
           rows.append({"id": r.id, "team": r.team, "month": m,
                        "cost": loaded / 12 + (one_time if k == 0 else 0),
                        "fte": 1, "effective_fte": min(1, (k + 1) / ramp_months)})
   plan = pd.DataFrame(rows)
   ```
   In a spreadsheet, use a role-by-month grid with formulas referencing the inputs sheet, so one assumption change updates everything.
3. Add existing staff cost if the budget covers the whole team, and subtract expected attrition (departures stop cost; backfills start after time to fill).
4. **Scenarios:** base (plan as written), conservative (starts slip by the time-to-fill delay, some roles dropped), aggressive (earlier starts, more roles). Keep scenarios as flags or start-date offsets on the same rows, not separate copies.
5. **Compare to budget:** month where cumulative spend crosses budget, year-end spend, run-rate going into next year (annualized cost of everyone on payroll in the last month). Run-rate often matters more than this year's spend.
6. **Prioritize:** if over budget, sort roles by priority and show the cut line.

## Checks / Common mistakes

- Using base salary instead of loaded cost.
- Assuming every hire starts on the planned date; hiring usually slips.
- Counting a new hire as full capacity in month one.
- Forgetting next year's run-rate: a late-year hire is cheap this year and full cost next year.
- Currency and location differences mixed in one column without conversion.
- Hard-coded numbers inside formulas; keep every assumption in the inputs sheet.
- Check totals: headcount at year end equals current staff plus hires minus departures.

## Output

The model (spreadsheet or notebook), a one-page summary per scenario: headcount by quarter, spend vs budget by month, year-end run-rate, the cut line if over budget, and the list of assumptions with owners. Mark it as a draft for finance and HR review.
