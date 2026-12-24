---
name: cross-channel-budget-pacing
description: Paces one monthly media budget across Google Ads, Meta, LinkedIn, TikTok, Microsoft and other platforms from spend-to-date exports, flags platforms ahead or behind pace, projects month-end spend and suggests daily budgets to land on target. Use when the user asks "are we on pace", "budget pacing", "will we overspend this month", "how much should we spend per day to hit budget" or shares spend exports mid-month.
---

# Cross-channel budget pacing

Use this mid-month to check every platform's spend against plan and fix pace before month end. It suggests changes; it never applies them.

## Inputs

- Spend-to-date per platform for the current month: platform export or a report with date and spend (daily rows preferred, so the current run rate can be measured).
- Monthly budget per platform and the total, each with its currency (ISO 4217 code: USD, EUR, GBP…).
- Today's date and the time zone each account reports in. Note whether today's spend is partial; by default count complete days only (through yesterday).
- Optional: planned flighting (weights per day or per week, e.g. "40% in the last week", "no spend on Sundays"), and the tolerance (default ±10% of expected spend to date).

Ask for anything missing; never assume a budget.

## Step 1: expected spend to date

- Without flighting: `expected = budget × days_elapsed / days_in_month`, where days_elapsed counts complete days.
- With flighting: give each day of the month a weight; `expected = budget × sum(weights of elapsed days) / sum(all weights)`.

## Step 2: pace

- `pace_gap = spent − expected`; `pace_% = spent / expected − 1`.
- Flag **ahead** if pace_% > +tolerance, **behind** if < −tolerance, else on pace. Do this per platform and for the total (per currency).

## Step 3: projection at current run rate

- Run rate = average daily spend over the last 7 complete days (or all elapsed days if fewer than 7); say which.
- `projected = spent + run_rate × days_remaining` (with flighting, scale remaining days by their weights relative to elapsed days' weights).
- Projected over/under = projected − budget.

## Step 4: suggested daily budget

- `remaining = budget − spent`. Without flighting: `suggested_daily = remaining / days_remaining`. With flighting: allocate `remaining` across remaining days by weight and report the per-day values.
- If remaining is negative, the platform is already over budget: suggest pausing or the minimum spend the user's contracts require, and say the overspend amount.
- Platforms deliver against daily budgets imprecisely: Google Ads can spend up to 2× the average daily budget on a day while staying within 30.4 × daily budget per month; Meta can spend up to 75% above an ad set daily budget on a given day (both per their help centres; check the current wording). Mention this when suggesting budgets near the end of the month.
- Never apply changes. Output them for the user to make (or hand to the ads-mcp-playbook gate if an MCP server is connected).

## Currency rule

Keep each currency separate. Never add amounts across currencies. If the user wants one total, ask for the exchange rate and date they want to use, convert visibly in a separate column, and label it.

## Output

```
# Budget pacing · <month> · data through <date> (<n> of <n> days complete) · tolerance ±<x>%

| Platform | Currency | Budget | Spent | Expected | Pace % | Run rate/day | Projected month-end | Over/under | Suggested daily budget | Flag |
|---|---|---|---|---|---|---|---|---|---|---|
| Google Ads | USD | ... |
| Meta | USD | ... |
| Total (USD) | USD | ... |

Flags:
- <Platform>: <ahead/behind> by <amount> (<x>%) → at current rate ends at <projected> (<over/under>). Suggest <daily> from <date>.

Assumptions: complete days through <date>; run rate window <n> days; flighting <none / described>.
```

Round money to the currency's minor unit (ISO 4217; 0 decimals for JPY, 2 for USD/EUR).
