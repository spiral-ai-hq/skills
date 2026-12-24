---
name: funnel-retention-analysis
description: Analyzes conversion funnels and retention cohorts from Amplitude, Mixpanel or raw event exports (CSV, Parquet, warehouse tables). Defines steps and conversion windows, builds N-day and unbounded retention tables, finds drop-off points and segments that differ, and writes up the findings. Use when a user asks about funnel conversion, drop-off, activation, cohort retention curves, churn by signup week, or wants to rebuild an Amplitude or Mixpanel chart in SQL or pandas.
---

# Funnel and Retention Analysis

Builds funnels and retention cohorts that match product analytics tools, and explains where users drop off.

## When to use

- "Where do users drop off in onboarding / checkout?"
- "How does week-4 retention compare across signup cohorts?"
- Reconciling a number between Amplitude or Mixpanel and the warehouse.

## When not to use

- Causal claims ("feature X caused retention"). Funnels and cohorts show association; use an experiment or causal methods.
- Revenue or LTV forecasting. Mention it as a follow-up.

## Before you start

- Which source: Amplitude, Mixpanel, or an event table. Get the event names, user ID field, timestamp field and time zone.
- The exact funnel steps, their order, and the conversion window (for example 7 days from step 1).
- Retention definition: the start event (cohort), the return event, and the period (day, week, month).
- Identity: anonymous vs logged-in IDs, and whether the tool merges them. Amplitude and Mixpanel each have their own identity merge rules; check their docs before reconciling.
- Keep event-level and user-level data local. Report aggregates only.

## Workflow

1. **Inspect the events.** Count events per name per day. Look for gaps, duplicate events, renamed events, and test or internal users to exclude.

2. **Build the funnel.** Ordered funnel: a user reaches step k only if they did step k-1 first and within the window. Example in SQL (warehouse dialect may vary):

   ```sql
   with s1 as (
     select user_id, min(event_time) as t1
     from events where event_name = 'signup_started'
       and event_time >= '2026-11-01' and event_time < '2026-12-01'
     group by 1
   ), s2 as (
     select s1.user_id, min(e.event_time) as t2
     from s1 join events e on e.user_id = s1.user_id
     where e.event_name = 'signup_completed'
       and e.event_time > s1.t1 and e.event_time <= s1.t1 + interval '7 days'
     group by 1
   )
   select count(*) as step1, (select count(*) from s2) as step2 from s1;
   ```

   Report each step's count, step-to-step conversion and overall conversion.

3. **Time to convert.** Median and p90 time between steps. Long tails suggest a window that is too short.

4. **Retention cohorts.** Assign each user to a cohort by start-event period. For each later period, count users with the return event.
   - N-day (bounded): returned exactly in period N.
   - Unbounded (rolling): returned in period N or later.
   Amplitude and Mixpanel label these differently; confirm which one the chart used before comparing.

   ```python
   df["cohort"] = df.groupby("user_id")["first_seen"].transform("min").dt.to_period("W")
   df["period"] = ((df["event_time"] - df["first_seen"]).dt.days // 7)
   table = (df.groupby(["cohort", "period"])["user_id"].nunique()
              .unstack(fill_value=0))
   retention = table.div(table[0], axis=0)
   ```

5. **Censoring.** Recent cohorts have not had time to reach later periods. Blank out cells past today rather than showing zero.

6. **Segment.** Compare platform, acquisition channel, plan or country. Show the segment sizes; ignore tiny segments or mark them.

7. **Explain drop-off.** For the worst step, list the most common next events of users who did not convert, and check for errors or slow pages logged at that step.

## Checks / Common mistakes

- Match the tool's settings when reconciling: conversion window, ordering (strict or any order), counting unit (unique users vs totals), time zone, and identity merge.
- Exclude internal and test accounts and bots consistently.
- Do not average cohort percentages across cohorts of different sizes; weight by cohort size.
- A rise in retention after a tracking change is usually the tracking change.
- Report date range and data freshness on every chart.

## Output

- Funnel table (steps, users, step conversion, overall conversion) and a funnel chart.
- Retention triangle (cohort x period) with censored cells blank, plus a curve for the average.
- Segment comparison with sizes.
- Three to five plain-language findings, each with the number behind it, and suggested next questions.
- The SQL or notebook code used, so the numbers can be rerun.
