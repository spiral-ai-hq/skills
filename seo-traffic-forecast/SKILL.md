---
name: seo-traffic-forecast
description: Turns a keyword list with search volumes, current and target positions into an SEO traffic forecast by cluster and month, with low, mid and high cases and every assumption stated. Use when the user asks to "forecast SEO traffic", "estimate clicks if we rank", "build an SEO business case", "how much traffic will this content plan bring" or "project organic growth".
---

# SEO traffic forecast

Use this to put a defensible range on the clicks an SEO plan could bring, from keyword data the user supplies.

## Inputs

- Keyword export with, per keyword: keyword, monthly search volume, current position (blank = not ranking), target position, cluster/topic. Sources: Google Search Console (Performance export: queries with clicks, impressions, position), Ahrefs, Semrush or Google Keyword Planner.
- Brand terms (to split brand from non-brand).
- SERP features per keyword if the tool exports them (AI Overview, ads count, local pack, featured snippet, video).
- Forecast horizon in months (default 12) and the start month.
- The site's own Search Console data for the last 3 to 16 months, if available (used to build the click-through curve).

## Step 1: clean the list

- Remove keywords already at or above their target position: list them as "no change modelled".
- Keywords with no volume, or volume 0: do not forecast. List them under "no volume data".
- Deduplicate close variants that the tool counts separately only if the user agrees; otherwise keep and note possible double counting.
- Split brand / non-brand. Report them separately; brand demand depends on marketing, not rankings.

## Step 2: choose the click-through curve

Best to worst:

1. **The site's own curve**: from Search Console, group query rows by rounded position (1, 2, …, 20) for non-brand queries and compute CTR = clicks / impressions per position. Use positions with at least 1,000 impressions; mark thinner positions as low-confidence.
2. **A published study the user chooses** (name it, its date and sample in the assumptions).

Do not invent CTR figures. If neither source is available, ask the user which study to use before going on.

Adjust for SERP features only where the data marks them, and only with a stated factor the user accepts (for example "AI Overview present: multiply CTR by f_AIO"). Show the factor as an assumption; use a lower factor in the low case, a higher one in the high case.

## Step 3: time to rank

Ask for, or propose and label as an assumption, a ramp per keyword difficulty band, e.g.:

| KD band | Months to reach target (low / mid / high case) |

Between start and target month, interpolate position linearly. A keyword not ranking at all starts contributing only once it reaches position 20.

## Step 4: compute

For each keyword and month: `clicks = volume × seasonality_index(month) × CTR(position_in_month) × feature_factor`.

- Seasonality: use the tool's monthly volume trend if exported; otherwise index = 1 and say so.
- Incremental clicks = forecast clicks − clicks at current position (current position held flat).
- Cases: low = slow ramp, lowest CTR source/factor, target reached only for part of the list (state the share, e.g. 50%); mid = stated base; high = fast ramp, full list reaches target. Every difference between cases is an assumption written down.

Use a spreadsheet or Python; show the formula once.

## Rules

- Ranges, not points: never present the mid case alone.
- Volumes are tool estimates, often bucketed; say so.
- No revenue figures unless the user gives conversion rate and value per conversion; then show them as a separate, labelled layer.

## Output

```
# SEO traffic forecast: <site> · <start month> to <end month>
Keywords modelled: <n> non-brand, <n> brand · Excluded: <n> at target, <n> no volume

## Incremental monthly clicks by cluster (non-brand)
| Cluster | Keywords | Month 1 (L/M/H) | Month 3 | Month 6 | Month 12 | 12-month total (L/M/H) |

## Brand (separate)
| ... same columns ... |

## Assumptions
1. CTR curve: <source, date range, positions with low confidence>
2. SERP feature factors: <feature: factor per case>
3. Time to rank: <table>
4. Share of keywords reaching target per case
5. Seasonality source
6. Volume source and date

## Not forecast
- At target already: <list>
- No volume data: <list>
```
