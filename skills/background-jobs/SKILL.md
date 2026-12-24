---
name: background-jobs
description: Designs background jobs on any queue or job system (BullMQ, Sidekiq, Celery, Amazon SQS, Google Cloud Tasks, database-backed queues and others). Covers at-least-once delivery, idempotency keys, retries with exponential backoff and jitter, timeouts and visibility windows, dead-letter queues, scheduling and recurring jobs, the transactional outbox, and monitoring. Use when someone asks to move work to a background job, add a worker or queue, make jobs safe to retry, stop duplicate processing, set up a dead-letter queue, or debug stuck or failing jobs.
---

# Background Jobs

Designs jobs that can run twice, fail, and retry without harm, on whatever queue the project uses.

## When to use / When not to use

- Use for: emails, webhooks, imports, report generation, third-party API calls, anything slow or flaky that should not block a request.
- Not for: work the user must wait for in the same request (keep it inline), or streaming pipelines with ordering across millions of events (use a stream processor).

## Before you start

- Find the queue in use and its version. Retry, backoff and dead-letter settings differ by system; read that system's docs before setting option names.
- Ask what happens if the job runs twice, runs late, or never runs. That decides idempotency and alerting.
- Ask for volume, expected duration, and rate limits of any API the job calls.

## Workflow

1. **Assume at-least-once delivery.** Most queues can deliver a job more than once (worker crash after work but before ack, visibility timeout expiry, retries). Design for it.
2. **Keep payloads small.** Pass IDs and a version, not whole records. Load fresh data in the worker. Keep personal data out of payloads where possible, since queues and logs often keep them.
3. **Make the job idempotent.**
   - Give each job an idempotency key derived from the business action (`invoice-123-send`), not a random ID.
   - Record completion in the same database transaction as the effect, with a unique constraint on the key, and skip if already done.
   - For external APIs that accept an idempotency key header, pass the same key on every retry.
   - Prefer "set state to X" over "increment".
4. **Enqueue reliably.** If a job must be created when a database change commits, use a transactional outbox: write the job row in the same transaction, and a relay publishes it to the queue. Enqueuing before commit can run the job against data that is not there yet; after commit can lose the job on a crash.
5. **Retry with backoff and jitter.** Retry transient failures (timeouts, 5xx, 429) with exponential backoff plus random jitter, and a cap on attempts. Do not retry permanent failures (validation errors, 4xx other than 408 and 429); fail them at once. Examples to adapt after checking docs:
   - BullMQ: `queue.add(name, data, { attempts: 5, backoff: { type: "exponential", delay: 1000 } })`.
   - Celery: `@app.task(bind=True, autoretry_for=(TransientError,), retry_backoff=True, retry_jitter=True, max_retries=5)`.
   - Sidekiq: `sidekiq_options retry: 10`.
   - SQS: retries come from the visibility timeout and the redrive policy's `maxReceiveCount`.
6. **Set timeouts.** Every external call needs a timeout. The job timeout or visibility timeout must be longer than the job's worst normal run, or another worker picks it up while it is still running.
7. **Dead-letter queue.** After the last attempt, move the job to a dead-letter queue or failed set with the error and attempt count. Alert on DLQ growth. Provide a way to inspect and redrive after a fix.
8. **Scheduling.** For delayed jobs use the queue's delay feature. For recurring jobs use one scheduler (the queue's repeatable jobs, cron, or a cloud scheduler) and guard against overlap with a lock or unique job ID per period (`report-2026-12-24`).
9. **Concurrency and rate limits.** Limit worker concurrency per downstream API. Use the queue's rate limiter or a token bucket.
10. **Ordering.** Do not rely on order unless the queue guarantees it (for example SQS FIFO with message group IDs). Use version numbers or timestamps to ignore stale updates.
11. **Shutdown.** Workers finish or release in-flight jobs on SIGTERM. Long jobs save progress in checkpoints.
12. **Observe.** Track queue depth, job age (oldest waiting), success and failure rates, duration, and DLQ size. Log the job ID and idempotency key on every line.

## Checks / Common mistakes

- Non-idempotent side effects (double emails, double charges) on retry.
- Retrying validation errors forever.
- Backoff without jitter, causing retry storms after an outage.
- Visibility timeout shorter than the job.
- Enqueueing inside a transaction that later rolls back.
- No alert on DLQ growth, so failures pile up unseen.
- Huge payloads hitting queue size limits.
- Test by killing a worker mid-job and by forcing a failure on the last attempt.

## Output

- The job design: payload, idempotency key, retry policy, timeout, DLQ, schedule, concurrency.
- Worker and enqueue code for the project's queue.
- A test plan covering duplicate delivery, transient failure, permanent failure and worker crash.
- Metrics and alerts to add.
