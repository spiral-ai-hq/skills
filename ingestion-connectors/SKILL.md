---
name: ingestion-connectors
description: Sets up and debugs managed ingestion connectors in Airbyte and Fivetran. Covers choosing sync modes, primary keys and cursor fields, schema change handling, re-syncs, destination metadata columns, and triage of failed or slow syncs, missing rows and duplicates. Use when a user mentions Airbyte or Fivetran, a connector or connection that fails, incremental sync, cursor field, CDC, schema drift, historical re-sync, or rows missing in the warehouse after a sync.
---

# Ingestion Connectors

Helps configure Airbyte and Fivetran connections correctly and find the cause when a sync fails or the data looks wrong.

## When to use

- Setting up a new source-to-warehouse connection.
- Choosing between full refresh, incremental and CDC.
- A sync fails, is slow, or the destination has duplicates or missing rows.
- A source schema changed and downstream models broke.

## When not to use

- Writing a custom pipeline in code (Python, Spark). Mention the trade-off and stop.
- Transformations after load. Those belong to dbt or SQLMesh work.

## Before you start

- Which product and deployment: Airbyte Cloud, self-managed Airbyte (version), or Fivetran. Features and names differ by version; check the vendor's docs for the exact connector.
- Source type (database, SaaS API, files) and destination (Snowflake, BigQuery, Redshift, Databricks, Postgres).
- For databases: whether CDC is possible (Postgres logical replication, MySQL binlog, SQL Server CDC) and who can change source settings.
- Access to sync logs. Credentials stay in the tool's secret store; never paste them into chat or tickets.

## Workflow: setup

1. **Read the connector's doc page** (Airbyte "Sources" docs or Fivetran connector docs). It lists supported sync modes, required permissions and known limits.
2. **Pick a sync mode per stream.**
   - Airbyte modes: Full Refresh Overwrite, Full Refresh Append, Incremental Append, Incremental Append + Deduped. Deduped needs a primary key; incremental needs a cursor field (or CDC).
   - Fivetran manages incremental sync per connector; you choose tables and columns, sync frequency, and how schema changes are handled. Check whether history mode is available for the connector if you need change history.
3. **Choose the cursor carefully.** It must increase on every insert and update (for example `updated_at` set by the database). A cursor that is not updated on edits misses changes; a cursor with coarse precision and ties can skip rows at the boundary.
4. **Deletes.** Cursor-based incremental cannot see hard deletes. Use CDC, or soft-delete columns, or periodic full refresh. Fivetran marks deletions with `_fivetran_deleted` where the connector supports it.
5. **Schema changes.** Decide the policy up front: Airbyte lets you propagate column changes, propagate all changes, or ignore and pause; Fivetran offers allow all, allow columns, or block all. Downstream models should select explicit columns.
6. **Sync frequency** should match how fresh the data must be and the source API's rate limits.
7. **Run a first sync on a few streams**, check row counts against the source, then add the rest.

## Workflow: failure triage

1. **Read the failing attempt's log** and find the first error, not the last. Classify:
   - Auth or permission (401, 403, missing grant): credentials expired or scope missing.
   - Rate limit (429) or timeout: lower frequency, narrow streams, or ask the vendor for limits.
   - Source schema or type error: a new column, a type change, an invalid value.
   - Destination error: warehouse permissions, quota, column type mismatch.
   - CDC: replication slot or binlog retention too short, so the log position was lost; a full re-sync is usually needed.
2. **Missing rows:** check cursor field behavior, time zone of the cursor, whether rows were filtered by permissions on the source user, and whether the stream is selected.
3. **Duplicates:** Append modes keep every version by design. Use the Deduped mode, or dedupe downstream on the primary key ordered by the extraction timestamp. Airbyte writes metadata columns such as `_airbyte_extracted_at`; Fivetran writes `_fivetran_synced`. Confirm column names in the destination since they vary by version.
4. **Compare counts:** source `count(*)` with a time filter vs destination for the same window.
5. **Re-sync only when needed.** A historical re-sync of a large table can take long and load the source. Prefer resetting one stream or table over the whole connection.

## Checks / Common mistakes

- Every incremental stream has a cursor that changes on update and a primary key if deduping.
- Hard deletes are handled.
- Schema change policy is set and downstream models will not break silently.
- Self-managed Airbyte: connector versions are pinned and upgrades are tested on a copy first.
- Usage-based billing depends on rows synced. Before a large re-sync, tell the user to check the vendor's pricing page.

## Output

- Setup: a table per stream with sync mode, primary key, cursor, delete handling and frequency.
- Triage: the root cause with the log line that shows it, the fix, and the check that proves it worked (row counts or a clean sync).
