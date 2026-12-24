---
name: prefect-flows
description: Writes, tests and deploys Prefect workflows in Python. Covers flows and tasks, retries and timeouts, task caching and result persistence, concurrent task runs with submit and map, logging, deployments with serve, deploy or prefect.yaml, work pools and workers, and cron or interval schedules. Use when a user mentions Prefect, a @flow or @task decorator, a Prefect deployment, work pool, worker, prefect.yaml, scheduling a Python pipeline, or a flow run that failed or hung.
---

# Prefect Flows

Helps build Prefect flows that retry safely, avoid repeat work, and run on a schedule.

## When to use

- Turning a Python script or notebook into a scheduled pipeline.
- Adding retries, caching or concurrency to Prefect tasks.
- Creating or fixing a deployment, work pool or schedule.
- Debugging failed, crashed or stuck flow runs.

## When not to use

- Projects on another orchestrator (Airflow, Dagster) unless the user is migrating.

## Before you start

- Prefect version: `prefect version`. Prefect 2 and 3 differ (for example caching uses `cache_key_fn` in 2 and `cache_policy` in 3; some deployment commands changed). Check Prefect's docs for the installed major version.
- Where it runs: Prefect Cloud or self-hosted server (`prefect server start`), and the infrastructure (local process, Docker, Kubernetes, serverless).
- Where secrets live. Use Prefect Secret blocks or the platform's secret store, never literals in code.

## Workflow

1. **Structure the code.** One flow per pipeline; tasks for steps that can fail or be retried independently.

   ```python
   from datetime import timedelta
   from prefect import flow, task, get_run_logger
   from prefect.cache_policies import INPUTS   # Prefect 3

   @task(retries=3, retry_delay_seconds=[10, 60, 300], timeout_seconds=600)
   def extract(day: str) -> list[dict]:
       ...

   @task(cache_policy=INPUTS, cache_expiration=timedelta(hours=12))
   def transform(rows: list[dict]) -> list[dict]:
       ...

   @task(retries=2)
   def load(rows: list[dict]) -> int:
       ...

   @flow(log_prints=True)
   def daily_pipeline(day: str):
       logger = get_run_logger()
       rows = extract(day)
       out = transform(rows)
       n = load(out)
       logger.info("loaded %s rows for %s", n, day)

   if __name__ == "__main__":
       daily_pipeline("2026-12-23")
   ```

2. **Make tasks idempotent.** A retried `load` must not double-insert: use upserts or overwrite a partition keyed by `day`.

3. **Concurrency.** `future = task.submit(x)` runs a task concurrently and returns a future; `task.map(items)` fans out over a list. Resolve futures with `.result()` or pass them to downstream tasks. Use the task runner the docs recommend for the workload (threads by default; Dask or Ray integrations for distributed work).

4. **Caching and results.** Caching needs results to be persisted. Set result storage if runs happen on different machines, or cached results will not be found. Do not cache tasks with side effects.

5. **Run locally first:** `python flow.py`. Check the run in the UI.

6. **Deploy.** Pick one approach:
   - Simple, long-running process: `daily_pipeline.serve(name="daily", cron="0 6 * * *")`.
   - Work pools and workers for remote infrastructure:

     ```bash
     prefect work-pool create my-pool --type process
     prefect worker start --pool my-pool
     prefect deploy   # reads prefect.yaml, or prompts interactively
     ```

     Or in Python with `daily_pipeline.deploy(name=..., work_pool_name=..., image=...)` for container pools.
   - Schedules: cron (with a time zone), interval, or rrule. Set parameters per schedule if needed.

7. **Trigger a test run:** `prefect deployment run 'daily-pipeline/daily'` and watch the logs.

8. **Alerts.** Set up automations or notifications for failed and crashed states in the UI or via the docs' automation API.

## Debugging

- **Failed:** an exception in a task or flow. Read the task run logs.
- **Crashed:** the infrastructure died (out of memory, pod evicted). Check worker and container logs.
- **Stuck in Pending or Late:** no worker is polling the pool, or a concurrency limit is full. Check `prefect work-pool ls` and that a worker is running for the pool.
- Import errors on the worker: the worker's environment or image is missing a dependency, or the deployment's code pull step failed.

## Checks / Common mistakes

- Retries on non-idempotent tasks cause duplicates.
- Large objects passed between tasks get serialized; pass references (paths, table names) instead.
- Cron schedules default to UTC unless a time zone is set.
- Pin Prefect and dependencies in the image or requirements file used by workers.
- Confirm each CLI command with `prefect <command> --help` on the installed version.

## Output

- The flow code with retries, caching and logging in place.
- Deployment config (`prefect.yaml` or `.deploy`/`.serve` call), work pool and schedule.
- Evidence of one successful run (run ID and log excerpt) and how to trigger it again.
