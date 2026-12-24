---
name: django-project-conventions
description: Writes and changes Django code (settings, apps, models, migrations, views, serializers) the way a long-lived Django project expects, with generated migrations, expand/contract splits for risky schema changes, N+1-free list views and tests run before done. Use when the user asks to "add a model", "write a migration", "add an endpoint/view" or "change this Django app", or works in a repo with manage.py.
---

# Django project conventions

Use this for any change inside a Django project (a repo with `manage.py` and a settings module).

## 1. Read before writing

Do not write code until you have read:

- The settings module (`DJANGO_SETTINGS_MODULE` in `manage.py`, `wsgi.py` or `asgi.py`; often `config/settings/` split into `base.py`, `local.py`, `production.py`). Note `INSTALLED_APPS`, `AUTH_USER_MODEL`, `DATABASES` engine, `REST_FRAMEWORK` defaults (pagination class, `PAGE_SIZE`), `DEFAULT_AUTO_FIELD`.
- The custom user model if `AUTH_USER_MODEL` is set: always reference it as `settings.AUTH_USER_MODEL` in FKs and `get_user_model()` in code, never `django.contrib.auth.models.User`.
- Two existing apps: their layout (`models.py` vs `models/` package, `services.py`, `selectors.py`, `api/` or `views.py`, `serializers.py`, `tests/` vs `tests.py`), naming and test style.
- `python -m django --version` (or the pinned `Django` in requirements / `pyproject.toml`) so you only use APIs that exist in that version.

Match what you find. If the project has a `services.py` layer, business logic goes there; if it uses fat models, it goes in model methods. Do not introduce a new layer.

## 2. Models and migrations

1. Edit models, then generate the migration: `python manage.py makemigrations <app> --name <short_description>`. Never hand-write schema operations. Hand-written `RunPython` data migrations are fine, always with a `reverse_code` (use `migrations.RunPython.noop` if there is nothing to reverse).
2. Check there are no other pending model changes: `python manage.py makemigrations --check --dry-run` must report "No changes detected" after your migration exists.
3. For any migration touching a table that may hold over ~1M rows (ask the user if unknown), show `python manage.py sqlmigrate <app> <migration_number>` output and point out locking statements (e.g. `ALTER TABLE ... ADD COLUMN ... DEFAULT` on old PostgreSQL / MySQL, index builds without `CONCURRENTLY`). On PostgreSQL suggest `AddIndexConcurrently` from `django.contrib.postgres.operations` in a migration with `atomic = False`.
4. Flag a migration as **not backward compatible** when the old code still running during deploy would break:
   - dropping or renaming a column or table (`RemoveField`, `RenameField`, `RenameModel`, `DeleteModel`);
   - adding `NOT NULL` without a database default;
   - changing a column type in a way old code cannot read.
5. Split such a change into expand and contract:
   - **Expand** (deploy 1): add the new column nullable or with a default; code writes both old and new; backfill with a data migration or a batched management command.
   - **Contract** (deploy 2, after deploy 1 is live everywhere): stop reading the old column, then remove it. Use `SeparateDatabaseAndState` when the state change and database change must happen at different times.
6. Never edit a migration that has been applied in any shared environment; add a new one.

## 3. Views, serializers and queries

- Every list view, viewset or serializer that reads a relation uses `select_related` (FK / one-to-one) or `prefetch_related` (reverse FK / M2M, or `Prefetch(...)` with a filtered queryset).
- Every list endpoint is paginated: DRF `pagination_class` or the project's default; plain Django `ListView.paginate_by` or `Paginator`.
- Prove no N+1: in tests use `self.assertNumQueries(n)` (Django `TestCase`) or `django_assert_num_queries` (pytest-django) on a list with at least 3 rows.
- Keep business logic out of views and serializers: views parse input, call the service/model method, return the response.
- Wrap multi-write operations in `transaction.atomic()`; enqueue side effects with `transaction.on_commit`.
- Use the ORM with parameters; if raw SQL is needed, pass params (`cursor.execute(sql, [param])`), never f-strings.

## 4. Settings

- New settings read from the environment the way the project already does (`django-environ`, `os.environ`, `pydantic-settings`). Add a safe default for local, and list the variable in the output so deploy config gets updated.
- New apps go in `INSTALLED_APPS` in the base settings file.

## 5. Tests

- Detect the runner: `pytest.ini`, `pyproject.toml [tool.pytest.ini_options]` with `DJANGO_SETTINGS_MODULE`, or `conftest.py` means pytest-django; otherwise `python manage.py test`.
- Use the project's factories (`factory_boy` `factories.py`, `model_bakery`) if present; otherwise create objects directly.
- Cover: the happy path, permission denied, invalid input, and the query count on list endpoints.
- Run the tests for the touched apps, then the full suite if it runs in reasonable time. Paste the failing output if anything fails; do not report done on red.
- Also run `python manage.py check` and, before a release, `python manage.py check --deploy` with production settings.

## Ask the user when

- The table size for a schema change is unknown and the change could lock.
- The project mixes patterns and it is unclear where logic belongs.
- A change requires a downtime window or a multi-deploy rollout.

## Output

```
## Change summary
- What changed: <one or two lines>
- New migrations: <app>/migrations/00NN_name.py — <operations>; backward compatible: yes/no (<why>)
- Expand/contract plan: <deploy 1 / deploy 2 steps, or "not needed">
- New settings / env vars: <NAME (default) — purpose>
- Manual deploy steps: <backfill command, index build, or "none">
- Tests: <command> — <N passed / failures>
```
