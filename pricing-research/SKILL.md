---
name: pricing-research
description: Designs, runs and analyzes a pricing study using Van Westendorp Price Sensitivity Meter and Gabor-Granger willingness-to-pay surveys, including sample definition, survey wording, data cleaning, price range and optimal price points, demand and revenue curves, segment cuts, and a written price recommendation with caveats. Use when someone asks to "run a pricing survey", "do a Van Westendorp analysis", "Gabor-Granger", "find out what customers will pay", "test price points", "analyze willingness to pay" or "recommend a price for a new plan".
---

# Pricing Research (Van Westendorp and Gabor-Granger)

Measure what a target segment thinks a product is worth, and turn the results into a price recommendation the team can test.

## When to use
- New product or plan pricing, repricing, or packaging decisions where survey evidence helps.

## When not to use
- As the only input to a final price; combine with competitor data, costs, and live tests where possible.
- Regulated pricing (utilities, some insurance and finance) without the user's compliance review.

## Before you start
Ask for:
1. The product or plan, a clear description respondents will read, and the billing unit (per month, per seat, one-off).
2. Target segment(s) and how to reach them (customers, panel, prospects).
3. Candidate price points or the current price, and currency.
4. The analysis tool available (Python with pandas, R, or a spreadsheet).
5. Survey tool and any rules on contacting customers.

Responses can contain personal data; analyze locally and share only aggregated results.

## Workflow
1. **Sample.** Screen for people who would realistically buy. Plan for enough completes per segment to read the curves; consult a statistician or the user's research lead on sample size. Do not mix segments in one curve.
2. **Van Westendorp questions** (open numeric answers, after showing the description):
   - At what price would you consider it so expensive that you would not consider buying it? (too expensive)
   - At what price would you consider it expensive, but still consider buying it? (expensive)
   - At what price would you consider it a bargain, a great buy for the money? (cheap)
   - At what price would it be so cheap that you would question its quality? (too cheap)
   Optional Newton-Miller-Smith extension: purchase likelihood at the respondent's "cheap" and "expensive" prices.
3. **Gabor-Granger.** Show one price at a time from a set of 5 to 7 points and ask purchase likelihood (yes or no, or a 5-point scale). Move up after yes and down after no, or randomize; keep the method fixed across respondents.
4. **Clean.** Answers should rise in order: too cheap, then cheap, then expensive, then too expensive. Drop respondents who break this order, speeders, and extreme outliers by a stated rule. Report how many were removed.
5. **Analyze Van Westendorp.** Build cumulative curves over a price grid: "too cheap" and "cheap" as the share answering at or above each price; "expensive" and "too expensive" as the share answering at or below it. Common intersections:
   - Point of marginal cheapness: too cheap crosses "not cheap" (1 minus cheap).
   - Point of marginal expensiveness: too expensive crosses "not expensive" (1 minus expensive).
   - Optimal price point: too cheap crosses too expensive.
   - Indifference price point: cheap crosses expensive.
   Definitions vary between sources; state the ones used. The range between marginal cheapness and marginal expensiveness is the acceptable range.
6. **Analyze Gabor-Granger.** Share willing to buy at each price (top box or top two box, stated), then expected revenue index = price x share. The peak is the revenue-maximizing point within the tested range only. Apply a calibration factor to stated intent only if the user has one from past data.
7. **Segments.** Repeat by segment (company size, region, current plan); show differences only where samples are large enough.
8. **Recommend.** Give a price or narrow range, the evidence, risks (stated intent overstates real buying), and a live test plan (A/B test on a pricing page, sales pilot, or staged rollout).

## Analysis sketch (Python)
```python
import numpy as np, pandas as pd
df = pd.read_csv("vw.csv")  # columns: too_cheap, cheap, expensive, too_expensive
ok = (df.too_cheap < df.cheap) & (df.cheap < df.expensive) & (df.expensive < df.too_expensive)
df = df[ok]
grid = np.linspace(df.min().min(), df.max().max(), 500)
too_cheap = [(df.too_cheap >= p).mean() for p in grid]
cheap = [(df.cheap >= p).mean() for p in grid]
expensive = [(df.expensive <= p).mean() for p in grid]
too_exp = [(df.too_expensive <= p).mean() for p in grid]
# Find each intersection where the difference between two curves changes sign.
```
Some studies allow equal answers (for example cheap equal to expensive); state the rule used.

## Checks / Common mistakes
- Description shown must match what will be sold; changing features changes the answers.
- Anchoring: do not show current or competitor prices before Van Westendorp questions unless that is the intent.
- Currency, tax and billing period must be clear in each question.
- Do not extrapolate demand outside the tested price range.
- Pricing affects revenue and possibly contracts; the final decision belongs to the business owner, with finance review.

## Output
1. Method summary: sample, segments, questions, cleaning rules, removed count.
2. Van Westendorp chart and table of the four points per segment.
3. Gabor-Granger demand and revenue curve with the table behind it.
4. Recommendation memo with caveats and a test plan.
5. The analysis code or spreadsheet used.
