---
name: incrementality-test
description: "Designs and reads geo holdout or conversion lift tests that show whether an ad channel drives sales it would not have got anyway: matched markets, power and minimum detectable effect, a pre-registered decision rule, and a readout with intervals. Use when the user asks \"is this channel incremental\", \"design a geo test\", \"holdout test\", \"conversion lift\", \"matched market test\" or \"did the test work\"."
---

# Incrementality test

Use this to plan a geo-based holdout or lift test before launch, and to read it after. Two outputs: a one-page plan and a one-page readout.

## Inputs

- Channel and what changes in test regions (spend off, spend up by X%, new channel on).
- KPI (orders, revenue, sign-ups) and where it is measured (a source not attributed by the ad platform: backend sales, CRM).
- Daily KPI by region for at least 8 weeks before the test (longer is better: 6 to 12 months lets you check seasonality). Regions = DMAs, states, postcodes groups, countries, or the ad platform's geo targets.
- Daily spend by region for the channel, and the budget window and length the user can afford.
- For a platform conversion lift study (Meta Conversion Lift, Google Conversion Lift), the platform runs the randomisation: use this skill for the decision rule and readout only.

If the history is under 8 weeks or has fewer than about 20 regions, say the test may not be readable and show why in the power step.

## Plan

### 1. Pick regions

- Regions must be targetable by the ad platform and measurable in the KPI source.
- Exclude regions with data gaps, one-off events in the pre-period, or overlapping tests.
- Match test and control by pre-period KPI correlation and level. Use a tool where possible: GeoLift (Meta, R package `GeoLift`: `GeoLiftMarketSelection()`), Google's `matched_markets` or `trimmed_match` Python packages. Without them: for each candidate test region, find control regions maximising Pearson correlation of daily (or weekly) KPI over the pre-period, and check the scaled difference.
- Show match quality: pre-period correlation, mean absolute percentage error of control predicting test, and a chart of test vs synthetic control.

### 2. Power and minimum detectable effect

- Simulate: apply a synthetic lift of x% to test regions in past periods of the planned length, estimate it with the planned method, repeat across start dates. MDE = smallest lift detected in at least 80% of simulations with the chosen false-positive rate (default α = 0.10 two-sided for marketing tests; state it). GeoLift: `GeoLiftPower()`.
- Convert MDE to KPI units and compare with what the spend could plausibly drive (spend ÷ the user's current cost per KPI). If the expected effect is below the MDE, the test is too small: say so and offer longer duration, more test regions, or a larger spend change.

### 3. Write the plan (set before launch)

The decision rule must be fixed before the test starts, so the result cannot be read to fit a preference.

## Readout

1. Confirm the test ran as planned: spend actually changed in test regions only (spend by region), no leakage, no outages. List deviations.
2. Estimate the counterfactual with the pre-registered method: synthetic control (GeoLift `GeoLift()`), Bayesian structural time series (R `CausalImpact`), or difference-in-differences against matched controls.
3. Report lift = actual − counterfactual over the test period, in KPI units and %, with the interval (confidence or credible, name which and the level). Cost per incremental KPI = incremental spend ÷ incremental KPI, with its interval.
4. Apply the decision rule as written.

Rules: never call a result significant without the interval; if the interval includes zero, report "inconclusive" plainly and what the interval rules out. Do not re-slice regions or dates after seeing results unless labelled as exploratory.

## Output templates

```
# Test plan: <channel> incrementality · <dates>
Hypothesis: <channel> drives incremental <KPI>.
Design: geo holdout · Test regions (<n>): <list> · Control: <list or synthetic> · Pre-period: <dates>
Treatment: <spend change, $ per day in local currency> · Duration: <weeks> · Cool-down: <days>
Match quality: correlation <r>, MAPE <x>% · MDE: <x>% (<n> KPI) at power 80%, α <x>
Expected effect from spend: <n> KPI → readable: yes/no
Method: <GeoLift / CausalImpact / DiD>
Decision rule: if lift interval lower bound > 0 and cost per incremental KPI < <threshold>, then <action>; if interval includes 0, <action>.
Risks: <seasonality, other campaigns, stock-outs>
```

```
# Readout: <channel> · <dates>
Ran as planned: <yes / deviations>
| Metric | Actual | Counterfactual | Lift | Lift % | Interval (<level>) |
Cost per incremental <KPI>: <value> (<interval>)
Decision per rule: <action>
What the numbers do not show: <limits>
```
