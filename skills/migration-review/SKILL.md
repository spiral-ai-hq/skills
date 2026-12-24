---
name: migration-review
description: Reviews database migrations in a pull request for table locks, slow backfills, rolling-deploy breakage and a safe rollback before they ship. Use when the user says "review this migration", "is this migration safe", "will this lock the table", or a PR touches SQL, Rails, Django, Prisma, Flyway, Alembic or Knex migration files.
---

# Migration review

Use this when a diff adds or changes schema migrations and someone needs to know whether it can run on a live database without an outage.

## Inputs

- The diff (`git diff <base>...HEAD`, or `gh pr diff <number>`).
- The database engine and major version. Find it in the repo before asking: `docker-compose*.yml` image tags (`postgres:16`), `.tool-versions`, `config/database.yml`, `settings.py` `DATABASES`, `schema.prisma` `datasource.provider`, Terraform `engine_version`, CI service containers.
- Row counts of the touched tables. Ask for them if no database connector or schema dump with statistics is available.

If the engine version cannot be found, ask once. Lock behaviour differs between versions (see the Postgres notes below), so do not guess.

## Steps

1. **Find every migration file in the diff.** Patterns:
   - Raw SQL: `migrations/*.sql`, `db/migrate/*.sql`
   - Rails: `db/migrate/*_*.rb` (also check `db/schema.rb` / `db/structure.sql`)
   - Django: `*/migrations/[0-9]*_*.py`
   - Prisma: `prisma/migrations/*/migration.sql`
   - Flyway: `V<version>__*.sql`, undo files `U<version>__*.sql`
   - Alembic: `alembic/versions/*.py` (`upgrade()` / `downgrade()`)
   - Knex: `migrations/*.js|ts` (`exports.up` / `exports.down`)
2. **Get the real SQL**, not the ORM call, wherever a tool can print it:
   - Django: `python manage.py sqlmigrate <app_label> <migration_name>` and `--backwards` for the reverse.
   - Alembic: `alembic upgrade <from_rev>:<to_rev> --sql` (offline mode).
   - Prisma: the `migration.sql` file is the SQL.
   - Rails: read the methods; `ActiveRecord` maps them one-to-one (for example `add_index` → `CREATE INDEX`). If the repo uses the `strong_migrations` gem, run its checks via `bin/rails db:migrate` on a scratch database.
   - Knex: `knex migrate:up --debug` on a scratch database prints the queries.
3. **Classify every statement** with the lock it takes and what that blocks. Use the table in `references/locks.md`. Postgres essentials:
   - `ALTER TABLE` of almost any kind takes `ACCESS EXCLUSIVE`: blocks reads and writes for its duration, and queues behind any long-running query, so it can stall all traffic even when the change itself is instant.
   - `CREATE INDEX` (non-concurrent) takes `SHARE`: blocks writes, not reads, for the whole build.
   - `CREATE INDEX CONCURRENTLY` takes `SHARE UPDATE EXCLUSIVE`: no read/write block, but cannot run inside a transaction (Rails: `disable_ddl_transaction!` plus `algorithm: :concurrently`; Django: `AddIndexConcurrently` with `atomic = False`; Alembic: `with op.get_context().autocommit_block():`).
4. **Flag the known hazards:**
   - Non-concurrent index creation on a table with traffic.
   - Column type changes that rewrite the table (`ALTER COLUMN ... TYPE`), except binary-compatible ones such as `varchar(n)` → `varchar(m>n)` or `varchar` → `text` on Postgres.
   - `ADD COLUMN ... DEFAULT <volatile expr>` (for example `now()`, `gen_random_uuid()`): rewrites the table. A constant default is metadata-only on Postgres 11+.
   - `SET NOT NULL` on an existing column: full scan under `ACCESS EXCLUSIVE`. On Postgres 12+ add `CHECK (col IS NOT NULL) NOT VALID`, `VALIDATE CONSTRAINT`, then `SET NOT NULL` (no scan), then drop the check.
   - `ADD FOREIGN KEY` / `ADD CHECK` without `NOT VALID`: validates every row under lock. Rewrite as `NOT VALID` then `VALIDATE CONSTRAINT` in a separate step.
   - Renames or drops of columns or tables the currently deployed app still reads.
   - Data backfills (`UPDATE` without `WHERE`/batching) inside the schema migration.
   - Missing `SET lock_timeout` (suggest `SET lock_timeout = '5s'` so a blocked `ALTER` fails fast instead of queueing traffic).
   - MySQL/InnoDB: check `ALGORITHM=INSTANT|INPLACE, LOCK=NONE` is possible for the operation (MySQL 8.0 "Online DDL Operations" table); otherwise suggest `gh-ost` or `pt-online-schema-change`.
5. **Size the backfill.** With database access, estimate rows: Postgres `SELECT reltuples::bigint FROM pg_class WHERE relname = '<table>';`, MySQL `SELECT TABLE_ROWS FROM information_schema.TABLES WHERE TABLE_NAME = '<table>';`. Without it, ask the user for the row count and mark the risk "Unknown" until answered. Treat a rewrite or single-statement `UPDATE` over ~1M rows as High.
6. **Check the down migration.**
   - It exists (Prisma has no down migrations; Flyway undo needs `U` files; say so rather than flag it as missing work if the team does not use them).
   - It reverses exactly what the up did, in reverse order.
   - Flag downs that destroy data (`DROP COLUMN` of a column the up populated, `DROP TABLE`) and ups that cannot be reversed (type narrowing, dropped data) with no backup plan.
7. **Check the rolling deploy (expand, then contract).** During a deploy the old app version runs against the new schema. Search the PR's app code and the base branch:
   - A dropped or renamed column must already be unused by the deployed version (Rails: `self.ignored_columns`; Django: remove the field in an earlier release).
   - A new `NOT NULL` column without a default breaks inserts from the old version.
   - The safe order is: add nullable column → deploy code writing both → backfill in batches → deploy code reading new → enforce constraint → drop old, each in its own release.

## Output

Start with one line: engine and version, number of migration files, and overall verdict (Safe to ship / Ship with changes / Do not ship).

| # | File | Statement | Lock | Blocks | Risk | Safer rewrite |
|---|------|-----------|------|--------|------|---------------|
| 1 | `db/migrate/20261224_add_index.rb` | `CREATE INDEX idx_orders_user ON orders(user_id)` | SHARE | Writes | High (orders ≈ 40M rows) | `CREATE INDEX CONCURRENTLY` with `disable_ddl_transaction!` |

Risk: **High** = blocks reads or writes for longer than a few seconds on a live table, or loses data. **Medium** = brief exclusive lock, or breaks the old app version during deploy. **Low** = metadata-only or new empty table.

Then, in short sections:
- **Backfill:** rows affected, or "Unknown: need row count for `<table>`".
- **Rollback:** whether the down is correct and safe.
- **Rolling deploy:** any old-code/new-schema break, with file:line.
- **Questions for the author.**

See `references/locks.md` for the full Postgres lock table.
