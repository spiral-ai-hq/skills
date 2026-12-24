---
name: sqlite
description: Helps use SQLite well in applications and scripts. Covers schema design with type affinity and STRICT tables, foreign keys, indexes and EXPLAIN QUERY PLAN, WAL journal mode, busy_timeout and the single-writer concurrency limit, transactions, PRAGMA settings, schema migrations with user_version and ALTER TABLE limits, backups, and when SQLite is the wrong choice. Use when a user mentions SQLite, a .db or .sqlite file, database is locked errors, PRAGMA, WAL, slow SQLite queries, or migrating a SQLite schema.
---

# SQLite

Helps design, tune and migrate SQLite databases, and explains its concurrency limits plainly.

## When to use

- Embedded or local storage for apps, CLIs, tests, edge or mobile.
- "database is locked" errors or slow queries.
- Writing migrations for a SQLite schema.

## When not to use

- Many concurrent writers across machines, or the database on a network file system. Recommend a client-server database.

## Before you start

- SQLite library version: `sqlite3 --version` or `SELECT sqlite_version();`. Features depend on it (for example STRICT tables need 3.37+, `DROP COLUMN` 3.35+, `RENAME COLUMN` 3.25+). Check the SQLite docs for anything version-sensitive.
- The language binding (Python `sqlite3`, better-sqlite3, Go, Rust) since its transaction defaults differ.
- Read and write patterns: how many processes write, and how often.
- Back up the file before any migration.

## Workflow

1. **Connection settings** on every connection:

   ```sql
   PRAGMA journal_mode = WAL;      -- persistent; set once per database
   PRAGMA foreign_keys = ON;       -- off by default, per connection
   PRAGMA busy_timeout = 5000;     -- wait up to 5 s for locks
   PRAGMA synchronous = NORMAL;    -- common with WAL; FULL is safest
   ```

2. **Schema.** SQLite uses type affinity, so columns accept other types unless the table is STRICT:

   ```sql
   CREATE TABLE orders (
     id INTEGER PRIMARY KEY,           -- alias for rowid
     customer_id INTEGER NOT NULL REFERENCES customers(id),
     status TEXT NOT NULL CHECK (status IN ('placed','shipped','cancelled')),
     total_cents INTEGER NOT NULL,
     created_at TEXT NOT NULL DEFAULT (strftime('%Y-%m-%dT%H:%M:%fZ','now'))
   ) STRICT;
   ```

   Store money as integer minor units. Store times as ISO 8601 text in UTC or as integer Unix time, consistently.

3. **Indexes.** Index foreign keys and columns used in WHERE, JOIN and ORDER BY. Check plans:

   ```sql
   EXPLAIN QUERY PLAN SELECT * FROM orders WHERE customer_id = ? ORDER BY created_at DESC;
   CREATE INDEX idx_orders_customer_created ON orders(customer_id, created_at);
   ```

   `SCAN` on a large table means a missing index; `SEARCH ... USING INDEX` is good. Run `ANALYZE` or `PRAGMA optimize` periodically.

4. **Concurrency.** SQLite allows one writer at a time per database. WAL lets readers continue during a write. To avoid "database is locked":
   - Keep write transactions short.
   - Use `BEGIN IMMEDIATE` for transactions that will write, so the lock is taken up front rather than failing on upgrade.
   - Set `busy_timeout`.
   - Funnel writes through one connection or queue in high-write apps.
   WAL does not work on network file systems; keep the file on local disk.

5. **Batch writes in transactions.** Thousands of inserts in one transaction are far faster than autocommit per row. Use prepared statements with parameters, never string formatting.

6. **Migrations.** Track the version with `PRAGMA user_version`:

   ```python
   v = conn.execute("PRAGMA user_version").fetchone()[0]
   if v < 2:
       with conn:
           conn.execute("ALTER TABLE orders ADD COLUMN note TEXT")
           conn.execute("PRAGMA user_version = 2")
   ```

   `ALTER TABLE` supports rename table, rename column, add column and drop column (with limits). For other changes (change type, add constraint) use the documented 12-step pattern: create new table, copy data, drop old, rename new, recreate indexes and triggers, with foreign keys off and `PRAGMA foreign_key_check` after.

7. **Backups.** Do not copy the file while it is being written. Use `sqlite3 app.db ".backup backup.db"`, `VACUUM INTO 'backup.db'`, or the binding's backup API.

8. **Maintenance.** `PRAGMA integrity_check;` for corruption checks. `VACUUM` reclaims space but rewrites the whole file and needs free disk.

## Checks / Common mistakes

- Forgetting `PRAGMA foreign_keys = ON` per connection means constraints are not enforced.
- Python's `sqlite3` module manages transactions implicitly depending on version and settings; check its docs for `autocommit` and `isolation_level`.
- Long-running read transactions in WAL stop checkpoints and let the WAL file grow.
- Copying only the `.db` file while `-wal` has unmerged data loses recent writes.
- Concatenating user input into SQL causes injection; always bind parameters.

## Output

- Schema and PRAGMA setup, migrations with version numbers.
- Query plans before and after index changes.
- Notes on concurrency limits and whether SQLite fits the workload.
