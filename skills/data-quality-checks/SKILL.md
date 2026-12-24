---
name: data-quality-checks
description: Writes data contracts and automated data quality checks with Great Expectations (GX) or Soda (SodaCL), and wires them into a pipeline so bad data blocks or alerts. Covers schema, null, uniqueness, range, referential, freshness and volume checks, thresholds, and running checks in Airflow, Dagster, Prefect, dbt or CI. Use when a user asks for data validation, a data contract, expectations, Soda checks, checks.yml, freshness or row count alerts, or wants a pipeline to fail on bad data.
---

# Data Quality Checks

Turns agreed rules about a dataset into executable checks that run on every load.

## When to use

- Writing a data contract between a producer and consumers.
- Adding checks to a table or pipeline step.
- Moving ad hoc SQL checks into Great Expectations or Soda.

## When not to use

- dbt-only projects that only need simple tests: dbt's built-in `unique`, `not_null`, `accepted_values` and `relationships` tests may be enough.
- Investigating one bad number by hand.

## Before you start

- Which tool and version. Great Expectations changed its API heavily in 1.0 (Fluent data sources, `gx.get_context()`, Expectation classes); Soda has Soda Core (open source, `soda scan`) and Soda Cloud features. Check the current docs for the installed version before writing code.
- The data source (Postgres, Snowflake, BigQuery, Spark, pandas) and how the pipeline runs.
- Who owns the dataset and who should get alerts.
- Keep sample rows that fail checks out of public tickets if they contain personal data.

## Workflow

1. **Write the contract first, in plain terms.** For each dataset: owner, schema (columns, types, nullability), keys, allowed values, freshness target, expected volume range, and what happens on breach (block or warn). Store it in the repo as YAML or Markdown.

2. **Translate into checks.** Cover these kinds:
   - Schema: required columns present, types as agreed.
   - Completeness: not-null on required columns.
   - Uniqueness: primary key unique.
   - Validity: ranges, accepted values, regex for formats.
   - Referential: foreign keys exist in the parent.
   - Freshness: max timestamp within the target.
   - Volume: row count within an expected band versus history.

3. **Soda (SodaCL)** example `checks.yml`:

   ```yaml
   checks for orders:
     - row_count > 0
     - missing_count(order_id) = 0
     - duplicate_count(order_id) = 0
     - invalid_count(status) = 0:
         valid values: [placed, shipped, cancelled, returned]
     - freshness(created_at) < 2h
     - schema:
         fail:
           when required column missing: [order_id, customer_id, created_at]
   ```

   Run: `soda scan -d <datasource_name> -c configuration.yml checks.yml`. A non-zero exit code means failures or errors; use that to fail the pipeline step.

4. **Great Expectations (1.x)** example:

   ```python
   import great_expectations as gx
   context = gx.get_context()
   ds = context.data_sources.add_postgres("wh", connection_string="${PG_CONN}")
   asset = ds.add_table_asset("orders", table_name="orders")
   batch_def = asset.add_batch_definition_whole_table("all")
   suite = context.suites.add(gx.ExpectationSuite(name="orders"))
   suite.add_expectation(gx.expectations.ExpectColumnValuesToNotBeNull(column="order_id"))
   suite.add_expectation(gx.expectations.ExpectColumnValuesToBeUnique(column="order_id"))
   suite.add_expectation(gx.expectations.ExpectColumnValuesToBeInSet(
       column="status", value_set=["placed", "shipped", "cancelled", "returned"]))
   ```

   Run with a Validation Definition and a Checkpoint, and fail the step when the result's `success` is false. Confirm method names against the GX docs for the installed version; 0.x code looks different.

5. **Wire into the pipeline.** Run checks right after load and before downstream transforms or publishing. In an orchestrator, make the check a task that downstream tasks depend on. Use warn for new checks until thresholds are tuned, then promote to fail.

6. **Alerts.** Send failures to the owning team's channel with the dataset, check, observed value and a link to the run.

7. **Keep secrets out of files.** Use environment variables for connection strings.

## Checks / Common mistakes

- Every check maps to a line in the contract, and every contract rule has a check.
- Volume and freshness thresholds come from history, not guesses. Look at the last few weeks first.
- Checks on huge tables should filter to the newly loaded partition.
- A check that always fails gets ignored. Fix or remove it.
- Run the checks once against known-bad data to confirm they fail.

## Output

- The contract file.
- The check files (`checks.yml` or GX suite code) and the pipeline task that runs them.
- A short run result showing pass and a deliberate fail.
