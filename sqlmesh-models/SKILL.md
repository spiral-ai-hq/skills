---
name: sqlmesh-models
description: Builds and maintains SQLMesh projects. Covers MODEL blocks and model kinds (FULL, VIEW, INCREMENTAL_BY_TIME_RANGE, INCREMENTAL_BY_UNIQUE_KEY, SCD_TYPE_2, SEED), the plan and apply flow, virtual data environments, breaking versus non-breaking changes, backfills, audits and YAML unit tests. Use when a user mentions SQLMesh, sqlmesh plan, sqlmesh run, a MODEL block, @start_ds or other macros, virtual environments, audits, or migrating dbt models to SQLMesh.
---

# SQLMesh Models

Helps write SQLMesh models, test them, and promote changes through plans without unneeded backfills.

## When to use

- Creating a SQLMesh project or adding models.
- Choosing a model kind or making a model incremental.
- Reading or applying a plan, or understanding why it wants a backfill.
- Adding audits and unit tests.

## When not to use

- dbt-only projects (unless migrating).
- Warehouse tuning unrelated to SQLMesh.

## Before you start

- SQLMesh version (`sqlmesh --version`) and the gateway/engine in `config.yaml` (DuckDB, Snowflake, BigQuery, Databricks, Postgres and others). Syntax and defaults change between releases; check the SQLMesh docs for the installed version.
- The default SQL dialect (`model_defaults.dialect`).
- Which environments exist (`prod` plus dev environments) and who may apply to prod.
- Keep warehouse credentials in environment variables referenced from config, not in files.

## Workflow

1. **Start a project** if none exists: `sqlmesh init duckdb` (use the user's dialect). This creates `config.yaml`, `models/`, `audits/`, `tests/`, `macros/`, `seeds/`.

2. **Write models with a MODEL block.**

   ```sql
   MODEL (
     name analytics.daily_orders,
     kind INCREMENTAL_BY_TIME_RANGE (
       time_column order_date
     ),
     start '2025-01-01',
     cron '@daily',
     grain (order_date, customer_id),
     audits (
       not_null(columns := (order_date, customer_id)),
       unique_combination_of_columns(columns := (order_date, customer_id))
     )
   );

   SELECT
     order_date,
     customer_id,
     count(*) AS orders,
     sum(amount) AS revenue
   FROM raw.orders
   WHERE order_date BETWEEN @start_ds AND @end_ds
   GROUP BY order_date, customer_id
   ```

   The `WHERE` on the time column is required for time-range incremental models; SQLMesh fills `@start_ds` / `@end_ds` per interval.

3. **Pick the kind:**
   - `VIEW`: cheap, always current, recomputed on read.
   - `FULL`: rebuilt every run; fine for small tables.
   - `INCREMENTAL_BY_TIME_RANGE`: event or fact data partitioned by time.
   - `INCREMENTAL_BY_UNIQUE_KEY`: upserts by key (`unique_key (id)`).
   - `SCD_TYPE_2_BY_TIME` / `SCD_TYPE_2_BY_COLUMN`: history of slowly changing dimensions.
   - `SEED`: static CSV in `seeds/`.
   - `EXTERNAL`: tables SQLMesh reads but does not manage.

4. **Plan in a dev environment:** `sqlmesh plan dev`. SQLMesh shows changed models, classifies each direct change as breaking or non-breaking (or asks), lists downstream models affected, and the intervals to backfill. Breaking changes backfill downstream models; non-breaking ones only the changed model.

5. **Virtual environments.** A dev plan builds new physical tables only for changed models and exposes them through views in a schema suffixed with the environment name (for example `analytics__dev`). Unchanged models point at existing tables, so a dev environment rebuilds only what changed. Promoting to prod with `sqlmesh plan` (prod is the default) swaps views to the already-built tables when the change was built in dev.

6. **Forward-only changes** for very large tables: mark the model or plan forward-only so new logic applies to new intervals without rebuilding history. Use with care; history then mixes old and new logic.

7. **Run on schedule:** `sqlmesh run` processes missing intervals per each model's `cron`. Schedule it in an orchestrator or cron.

8. **Unit tests** in `tests/*.yaml`:

   ```yaml
   test_daily_orders:
     model: analytics.daily_orders
     inputs:
       raw.orders:
         rows:
           - {order_date: 2026-12-01, customer_id: 1, amount: 10}
           - {order_date: 2026-12-01, customer_id: 1, amount: 5}
     outputs:
       query:
         rows:
           - {order_date: 2026-12-01, customer_id: 1, orders: 2, revenue: 15}
   ```

   Run `sqlmesh test`. `sqlmesh create_test` can generate fixtures from real data; review them for personal data before committing.

9. **Audits** run after each model evaluation and block on failure unless marked non-blocking. Custom audits are SQL files in `audits/` that return failing rows. Run them alone with `sqlmesh audit`.

10. **Inspect:** `sqlmesh render <model>` shows the final SQL; `sqlmesh fetchdf "<query>"` runs a query.

## Checks / Common mistakes

- Missing time filter in an incremental model reprocesses everything each interval.
- `start` too early triggers a huge first backfill; set it to what is needed.
- Review the plan's breaking/non-breaking choices; marking a breaking change as non-breaking leaves downstream data stale.
- Keep `grain` accurate; some checks and table diffs rely on it.
- Run `sqlmesh test` and a dev plan before applying to prod.

## Output

- Model files, audits and tests.
- The dev plan summary (changes, categories, backfill intervals) and test results.
- The command to promote to prod, for the user or their CI to run.
