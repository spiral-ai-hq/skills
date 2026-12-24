---
name: metric-glossary
description: Creates and maintains a shared data dictionary and metric glossary for a team. Each metric gets a plain definition, owner, canonical SQL, grain, filters, source tables, caveats and a dated change history; each table and column gets a description. Use when a user asks to document metrics, write a data dictionary, define KPIs, resolve two teams' conflicting numbers, add descriptions to dbt models or a semantic layer, or audit metric definitions for drift.
---

# Metric Glossary

Keeps one trusted place where every metric and key column is defined, owned and versioned.

## When to use

- Starting a glossary for a team's KPIs.
- Two dashboards disagree on "active users" or "revenue".
- Adding or changing a metric and recording why.
- Documenting tables and columns (data dictionary).

## When not to use

- Building the dashboards themselves.
- Choosing which metrics matter for the business. Help structure the discussion, but the owner decides.

## Before you start

- Where the glossary will live: a Git repo of YAML or Markdown files, dbt `schema.yml` and semantic layer files, or a catalog tool (DataHub, OpenMetadata, Atlan, Unity Catalog). Match the existing format if there is one.
- Who owns each domain (a named person or team, not "data").
- Access to the SQL or BI definitions currently in use.
- Do not copy sample rows with personal data into the glossary.

## Workflow

1. **Inventory.** List metrics found in dashboards, reports and code. For each, record every place it is computed. Duplicates with different logic are the main finding.

2. **Use one entry format.** A YAML file per metric keeps diffs readable:

   ```yaml
   name: weekly_active_users
   label: Weekly active users (WAU)
   description: >
     Distinct users with at least one qualifying event in the
     7 days ending on the report date (UTC).
   owner: growth-analytics
   status: certified        # draft | certified | deprecated
   grain: day
   unit: users
   source_tables: [analytics.fct_events]
   filters:
     - exclude internal and test accounts
     - qualifying events: see list below
   sql: |
     select count(distinct user_id)
     from analytics.fct_events
     where event_time >= :report_date - interval '6 days'
       and event_time < :report_date + interval '1 day'
       and not is_internal
   caveats:
     - tracking for mobile web started 2026-03-02
   related: [daily_active_users, monthly_active_users]
   changes:
     - date: 2026-11-04
       by: growth-analytics
       change: excluded internal accounts
       impact: about a 2 percent drop in reported values
   ```

3. **Write definitions a non-analyst can read.** One or two sentences: what is counted, over what window, with what exclusions. Put the technical detail in `sql` and `filters`.

4. **Resolve conflicts.** For each duplicate, show the differences side by side (filters, time zone, identity, window), quantify the gap on the same date, and propose one canonical version. The owner signs off; record the decision in `changes`.

5. **Data dictionary.** For tables and columns, prefer the tool the team already uses. In dbt, descriptions go in `schema.yml` under `models:` and `columns:`, and `dbt docs generate` publishes them. If the team uses dbt's semantic layer (MetricFlow), define metrics there and keep the glossary entry pointing to it; check dbt's current docs for the metric spec, since it has changed between versions.

6. **Change process.** Every change is a pull request that updates the entry, adds a `changes` row with date and impact, and notifies dashboard owners. Deprecated metrics keep their entry with `status: deprecated` and a pointer to the replacement.

7. **Drift audit.** Periodically search BI tools and code for the metric's name and compare their logic with the canonical SQL. List mismatches.

## Checks / Common mistakes

- Every metric has exactly one owner and one canonical SQL.
- Time zone, window boundaries (inclusive or exclusive) and identity rules are stated.
- Ratios name both numerator and denominator metrics.
- No undefined abbreviations; define each once in the label.
- Change history records impact, not only the edit.
- Run the canonical SQL once to confirm it executes and returns a plausible value.

## Output

- Glossary files (or a single Markdown table if the user prefers) in the chosen format.
- A conflict report: metric, places computed, differences, gap size, proposed canonical definition.
- A short contributing note describing how to add or change an entry.
