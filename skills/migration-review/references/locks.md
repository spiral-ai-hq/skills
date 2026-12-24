# PostgreSQL locks taken by common DDL

Source: PostgreSQL documentation, "Explicit Locking" (13.3) and the `ALTER TABLE` reference page. Check the page for the exact major version in use.

| Statement | Lock | Blocks reads | Blocks writes | Rewrites / scans table |
|---|---|---|---|---|
| `CREATE TABLE` | none on existing tables | No | No | No |
| `ADD COLUMN` (no default, or constant default, PG 11+) | ACCESS EXCLUSIVE (brief) | Yes, briefly | Yes, briefly | No |
| `ADD COLUMN ... DEFAULT <volatile>` | ACCESS EXCLUSIVE | Yes | Yes | Rewrite |
| `ALTER COLUMN TYPE` (not binary-compatible) | ACCESS EXCLUSIVE | Yes | Yes | Rewrite (+ index rebuild) |
| `ALTER COLUMN SET NOT NULL` | ACCESS EXCLUSIVE | Yes | Yes | Scan (skipped on PG 12+ if a valid `CHECK (col IS NOT NULL)` exists) |
| `ALTER COLUMN SET DEFAULT` | ACCESS EXCLUSIVE (brief) | Yes, briefly | Yes, briefly | No |
| `DROP COLUMN` | ACCESS EXCLUSIVE (brief) | Yes, briefly | Yes, briefly | No |
| `RENAME COLUMN` / `RENAME TO` | ACCESS EXCLUSIVE (brief) | Yes, briefly | Yes, briefly | No |
| `ADD CONSTRAINT ... CHECK` | ACCESS EXCLUSIVE | Yes | Yes | Scan |
| `ADD CONSTRAINT ... CHECK ... NOT VALID` | ACCESS EXCLUSIVE (brief) | Yes, briefly | Yes, briefly | No |
| `ADD FOREIGN KEY` | SHARE ROW EXCLUSIVE on both tables | No | Yes | Scan |
| `ADD FOREIGN KEY ... NOT VALID` | SHARE ROW EXCLUSIVE (brief) | No | Yes, briefly | No |
| `VALIDATE CONSTRAINT` | SHARE UPDATE EXCLUSIVE | No | No | Scan |
| `CREATE INDEX` | SHARE | No | Yes | Build |
| `CREATE INDEX CONCURRENTLY` | SHARE UPDATE EXCLUSIVE | No | No | Build (slower; leaves INVALID index on failure) |
| `DROP INDEX` | ACCESS EXCLUSIVE | Yes | Yes | No |
| `DROP INDEX CONCURRENTLY` | SHARE UPDATE EXCLUSIVE | No | No | No |
| `REINDEX` | ACCESS EXCLUSIVE on index, SHARE on table | Queries using the index | Yes | Build |
| `REINDEX CONCURRENTLY` (PG 12+) | SHARE UPDATE EXCLUSIVE | No | No | Build |
| `ADD PRIMARY KEY` / `UNIQUE` (new index) | ACCESS EXCLUSIVE | Yes | Yes | Build; instead `CREATE UNIQUE INDEX CONCURRENTLY` then `ADD CONSTRAINT ... USING INDEX` |
| `TRUNCATE` / `DROP TABLE` | ACCESS EXCLUSIVE | Yes | Yes | n/a (data loss) |
| `UPDATE` (backfill) | ROW EXCLUSIVE + row locks | No | Same rows | Every row touched; batch by primary key ranges |

"Brief" still means the statement waits for every running transaction on the table, and every later query waits behind it. Always pair with `SET lock_timeout`.

Any failed `CREATE INDEX CONCURRENTLY` leaves an `INVALID` index; find it with `SELECT indexrelid::regclass FROM pg_index WHERE NOT indisvalid;` and drop it before retrying.
