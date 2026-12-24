---
name: programmatic-dv360-audit
description: "Audits a Display & Video 360 or The Trade Desk programmatic account from report exports: spend on made-for-advertising sites, unknown apps and low-viewability placements, frequency over cap, deal vs open-auction performance and missing brand-safety exclusions, sorted by spend at risk with exclusion-list CSVs. Use when the user asks to \"audit DV360\", \"audit The Trade Desk\", \"programmatic waste\", \"MFA sites\", \"check our placements\" or \"brand safety review\"."
---

# Programmatic audit (DV360 / The Trade Desk)

Use this on report exports from a DSP. It finds where spend is wasted or exposed and produces exclusion lists for the user to upload; it never changes the account.

## Inputs (last 30 days)

Ask for these exports, CSV:

1. **Line item report**: line item, insertion order, spend, impressions, clicks, conversions, frequency cap settings, brand safety / verification settings, exclusion lists applied.
   - DV360: Reporting › create a Standard report with dimensions Line Item, Insertion Order; metrics Media Cost (Advertiser Currency), Impressions, Clicks, Total Conversions. Line item settings (frequency cap, exclusions) come from the line item list download or Structured Data Files (SDF) for line items.
   - The Trade Desk: My Reports › an ad group performance report; ad group settings from the ad group export.
2. **Inventory source report**: deal ID / inventory source, deal type (PMP, PG, open auction), spend, impressions, CPM, outcome KPI.
3. **Site/app report**: app/URL (domain or bundle ID), exchange, spend, impressions, viewable impressions or viewability rate (DV360 Active View: % Viewable Impressions; TTD: viewability from its measurement columns), clicks, conversions.
4. **Frequency/reach report**: unique reach and average frequency by line item (DV360 Reach report dimensions; TTD frequency report).
5. The user's current exclusion lists, MFA list if they license one, and their KPI target (CPA, ROAS, vCPM).

If an export is missing, run the rest and list the checks skipped.

## Checks

1. **Made-for-advertising (MFA) sites.** There is no single official list. Use the user's licensed list (from their verification vendor) if they have one. Otherwise flag domains showing MFA traits per the ANA Programmatic Media Supply Chain Transparency Study definition: high ad-to-content ratio, heavy paid traffic arbitrage, rapid ad refresh, many ad slots, generic templated content. Mark each "suspected MFA" with the trait seen; never state it as certain.
2. **Unknown or undisclosed inventory.** Rows labelled unknown, `(not set)`, anonymous, or app bundle IDs that do not resolve to a store listing. Total their spend.
3. **Low viewability.** Placements with ≥1,000 impressions and viewability below 30% (or the user's threshold; MRC standard: 50% of pixels in view for 1 continuous second for display, 2 seconds for video). Placements with zero measured impressions are "unmeasured", not "zero viewable".
4. **Frequency.** For each line item, compare its cap with observed average frequency; flag line items with no cap, and where reach data shows users above the cap (cross-device or cookie-less inventory can exceed caps: say so).
5. **Deal vs open auction.** Per inventory source: CPM, cost per outcome, viewability. Flag deals costing more per outcome than open auction by more than 20%, and deals with little delivery (possible targeting mismatch).
6. **Brand safety coverage.** Every active line item must have the account's exclusion lists and verification settings applied. List line items missing any.
7. **Performance outliers.** Sites/apps with spend ≥ 2× the account's target CPA and zero conversions.

## Data checks before the findings

- Reconcile total spend across the exports (line item vs site/app vs inventory source); differences above 2% usually mean a different date range, currency or filter: ask before going on.
- Use one currency (advertiser currency) and one time zone (the advertiser's) throughout; say which.
- Site/app reports often bucket low-volume placements as "Low volume inventory" or similar: report its spend and say it cannot be audited row by row.

## Ranking

Sort findings by **spend affected** (descending), in advertiser currency. Do not double-count a row flagged by two checks in the total: report the union.

## Exclusion lists

Write CSVs, one per type, matching the DSP's upload format:

- `exclude_domains.csv`: one domain per line, no protocol, no path (`example.com`).
- `exclude_apps.csv`: one app ID per line (Android package name like `com.example.app`; iOS numeric App Store ID).

Tell the user to review them and upload in DV360 (Channels / negative targeting lists) or TTD (site lists). Never apply them.

## Output

```
# Programmatic audit · <DSP> · <advertiser> · <date range> · Spend reviewed: <amount, currency>
Spend at risk (union): <amount> (<x>% of spend)

| # | Finding | Check | Line items / sources | Spend affected | Impressions | Evidence | Fix |
|---|---|---|---|---|---|---|---|

Files: exclude_domains.csv (<n>), exclude_apps.csv (<n>)
Checks skipped (missing export): <list>
```
