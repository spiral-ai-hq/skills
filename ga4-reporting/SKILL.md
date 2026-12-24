---
name: ga4-reporting
description: Builds Google Analytics 4 reports and answers analytics questions using GA4 Explorations, standard reports, the Google Analytics Data API (runReport, runRealtimeReport, getMetadata, checkCompatibility) and the BigQuery export, with correct key events, channel groupings and attribution settings. Use when someone asks for GA4 reporting, "pull traffic by channel from GA4", "build a funnel exploration", "which campaigns drive key events", "set up a GA4 report via API", "compare data-driven and last click attribution", or needs scheduled GA4 numbers in a sheet, notebook or dashboard.
---

# GA4 Reporting

Produce correct Google Analytics 4 numbers, from a quick exploration to an automated Data API pull.

## When to use
- Traffic, engagement, conversion (key event) and revenue reporting from a GA4 property.
- Funnel, path, cohort and segment questions.
- Automating a recurring report with the Data API or BigQuery.

## When not to use
- Universal Analytics data (shut down; historical exports only).
- Tag setup and debugging in Google Tag Manager, except to note gaps that block a report.

## Before you start
Ask for or check:
1. The GA4 property ID (numeric, in Admin > Property details) and the user's access role (Viewer is enough for reporting).
2. Which events are marked as key events (Admin > Data display > Key events; formerly called conversions) and whether ecommerce events (`purchase`, `add_to_cart`) are sent.
3. The reporting time zone and currency (property settings), date range, and comparison period.
4. Whether BigQuery export is linked (Admin > Product links > BigQuery links).
5. The attribution model and lookback windows in Admin > Data display > Attribution settings.

## Workflow
1. **Pick the tool.**
   - One-off visual analysis: Explore (Free form, Funnel exploration, Path exploration, Segment overlap, Cohort exploration, User lifetime).
   - Recurring table: Data API.
   - Raw event-level work, joins, or long history: BigQuery export (`events_YYYYMMDD` tables).
2. **Check names first.** Call getMetadata (or open the Data API Dimensions and Metrics reference) for exact API names. Common ones: dimensions `date`, `sessionDefaultChannelGroup`, `sessionSource`, `sessionMedium`, `sessionCampaignName`, `eventName`, `pagePath`, `country`, `deviceCategory`; metrics `activeUsers`, `newUsers`, `sessions`, `engagedSessions`, `engagementRate`, `eventCount`, `keyEvents`, `screenPageViews`, `totalRevenue`.
3. **Scope matters.** `session*` dimensions attribute to the session's source; `firstUser*` to first acquisition; event-scoped dimensions like `eventName` split counts per event. Do not mix scopes without saying so; use checkCompatibility when unsure.
4. **Call the Data API** (Python, package `google-analytics-data`):
   ```python
   from google.analytics.data_v1beta import BetaAnalyticsDataClient
   from google.analytics.data_v1beta.types import RunReportRequest, DateRange, Dimension, Metric
   client = BetaAnalyticsDataClient()  # uses Application Default Credentials
   req = RunReportRequest(
       property="properties/123456789",
       dimensions=[Dimension(name="sessionDefaultChannelGroup")],
       metrics=[Metric(name="sessions"), Metric(name="keyEvents")],
       date_ranges=[DateRange(start_date="28daysAgo", end_date="yesterday")],
   )
   resp = client.run_report(req)
   ```
   Auth: a service account added as a user on the property, or OAuth with the `https://www.googleapis.com/auth/analytics.readonly` scope. Page with `limit` and `offset`; read `row_count` for the total.
5. **Key event detail.** For a single key event, filter with a `dimension_filter` on `eventName`, or check the metadata for per-event metric names. Confirm in the GA4 UI that numbers match.
6. **Attribution.** Reports use the property's reporting attribution model (data-driven or paid and organic last click). Advertising > Attribution has model comparison and conversion paths. State which model each number uses.
7. **Realtime.** runRealtimeReport covers roughly the last 30 minutes (longer on GA4 360); it supports a limited dimension set.
8. **Validate.** Reconcile one number against the GA4 UI for the same range and time zone before sending a report.

## Checks / Common mistakes
- Thresholding: GA4 may withhold rows when Google signals or demographics are involved and user counts are small. The API response metadata flags it.
- Sampling and quotas: explorations can sample large ranges; the Data API has token quotas per property (set `return_property_quota=True` to see them). Check the current quota docs.
- `(not set)` and `(other)` rows mean missing parameters or high-cardinality limits; report them, do not drop them silently.
- Users are not additive across days or dimensions; do not sum `activeUsers`.
- Data for recent days can still change for a day or two.
- Do not export user-level data or IP-like identifiers into shared sheets.

## Output
- The report (table or chart) with date range, time zone, attribution model and filters stated.
- The exact API request or exploration settings, so it can be rerun.
- A short note on caveats: thresholding, sampling, `(not set)`, and data freshness.
