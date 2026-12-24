---
name: celery-task-design
description: Writes and reviews Celery, RQ or Dramatiq background tasks that survive retries, duplicate delivery and worker restarts - idempotency keys, id-only arguments, explicit retry and time limits, acks_late only when safe, enqueue after commit, and a run-twice test per task. Use when the user asks to "add a background job", "write a Celery task", "fix duplicate emails/charges from a worker" or "review our task queue code".
---

# Celery task design

Use this for any background task in Celery, RQ or Dramatiq. Queues deliver at least once: every task must be safe to run twice.

## 1. Detect the stack

- Celery: `from celery import shared_task` / `app.task`; config in `celery.py` or Django settings (`CELERY_*`). Note broker (Redis, RabbitMQ, SQS) and `task_acks_late`, `task_time_limit`, `worker_prefetch_multiplier` defaults.
- RQ: `from rq import Queue`, `queue.enqueue(...)`, `Retry(max=3, interval=[10, 30, 60])`.
- Dramatiq: `@dramatiq.actor(max_retries=..., time_limit=...)` (time_limit in ms).

Follow the project's existing task module layout and naming.

## 2. Rules for every task

1. **Idempotent.** Derive an idempotency key from the arguments (e.g. `f"send_receipt:{order_id}"`) and check it before any side effect:
   - a unique database row (`get_or_create` / `INSERT ... ON CONFLICT DO NOTHING`) recorded in the same transaction as the side effect, or
   - a state check (`if order.receipt_sent_at: return`), or
   - the external API's own idempotency key (e.g. an `Idempotency-Key` header for payment APIs that support it).
   A Redis `SET key NX EX` lock alone is not enough for money or email: it expires and is not transactional with the database.
2. **Pass ids, not objects.** Arguments are small JSON-serializable values (ids, strings). Never pass ORM instances, querysets, file contents or large dicts; reload state inside the task, and handle "row no longer exists" by returning cleanly.
3. **Explicit retries and limits** (Celery):
   ```python
   @shared_task(
       bind=True,
       autoretry_for=(requests.ConnectionError, requests.Timeout),
       retry_backoff=True,        # exponential: 1s, 2s, 4s...
       retry_backoff_max=600,
       retry_jitter=True,
       max_retries=5,
       soft_time_limit=60,
       time_limit=90,
   )
   def sync_invoice(self, invoice_id: int) -> None:
   ```
   Retry only on transient errors (network, timeouts, HTTP 429/5xx, deadlocks). Never retry on validation errors, 4xx client errors, `DoesNotExist` or programming errors: let them fail and be logged.
4. **`acks_late=True` only for idempotent tasks**, and say so in the docstring ("Idempotent: safe under acks_late; key = ..."). With acks_late a worker crash redelivers the message; with Redis/SQS also check the visibility timeout (`broker_transport_options={'visibility_timeout': ...}`) is longer than the longest task, or tasks run twice while still in progress. Pair with `task_reject_on_worker_lost=True` only if the task is idempotent.
5. **Enqueue after commit.** In Django: `transaction.on_commit(lambda: sync_invoice.delay(invoice.id))` (Celery 5.4+ also offers `delay_on_commit`). In SQLAlchemy, enqueue after `session.commit()` returns. Otherwise the worker can read the row before it exists.
6. **Time limits always.** Set `soft_time_limit` (catch `SoftTimeLimitExceeded` to clean up) and a hard `time_limit` a little above it.
7. **Long or fan-out work** goes in chunks: one task per batch of ids (`group`, `chunks`), never one task looping over millions of rows.
8. **No result backend use** unless the caller reads results; set `ignore_result=True` for fire-and-forget tasks.
9. **Scheduled tasks** (celery beat, rq-scheduler): guard against overlap with a lock or idempotency key per period (`"daily_report:2026-12-24"`).

## 3. Tests per task

Add a test that runs the task twice with the same input and asserts exactly one side effect:

```python
def test_send_receipt_is_idempotent(order, mailoutbox):
    send_receipt.apply(args=(order.id,))
    send_receipt.apply(args=(order.id,))
    assert len(mailoutbox) == 1
```

Also test: missing row (task returns without error), a transient error retries (mock the client to raise, assert `Retry` raised or retry count), a validation error does not retry. Use `task.apply()` or `CELERY_TASK_ALWAYS_EAGER` in tests; for RQ use `Queue(is_async=False)`; for Dramatiq the `StubBroker` and `Worker`.

## 4. Review checklist (existing code)

| Check | Look for |
|---|---|
| Objects in args | `.delay(obj)`, `.delay(user)` with a model instance |
| Enqueue before commit | `.delay(` inside `atomic()` without `on_commit` |
| Blanket retry | `autoretry_for=(Exception,)` |
| No limits | task without `time_limit` and no global `task_time_limit` |
| Unsafe acks_late | `acks_late=True` on a task with non-idempotent side effects |
| Unbounded loops | a single task iterating a full table |

## Output

```
| Task | Idempotency key | Args | Retries on | max_retries / backoff | Time limit | acks_late | Enqueued after commit | Run-twice test |
|---|---|---|---|---|---|---|---|---|
| sync_invoice | invoice_id + version | invoice_id | ConnectionError, Timeout | 5 / exp, max 600s | 60/90 s | yes (idempotent) | yes | test_sync_invoice_twice |

Findings: <file:line — problem — fix>
Tests: <command> — <result>
```
