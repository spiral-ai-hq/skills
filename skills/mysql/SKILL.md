---
name: mysql
description: Designs MySQL schemas, writes and tunes queries using EXPLAIN and EXPLAIN ANALYZE, picks indexes, and plans safe online schema migrations with InnoDB online DDL, gh-ost or pt-online-schema-change. Use when someone asks about MySQL or MariaDB table design, a slow query, reading an EXPLAIN plan, adding an index, the slow query log, or running an ALTER TABLE on a large production table without downtime.
---

# MySQL Schemas, Queries and Migrations

Helps design MySQL tables, find why a query is slow, and change large tables without locking production.

## When to use / When not to use

- Use for: MySQL 8.x schema design, query tuning, index choice, migration plans. Much applies to MariaDB and managed MySQL (Amazon RDS and Aurora MySQL, Cloud SQL, Azure Database for MySQL), but check their docs for differences.
- Not for: PostgreSQL or other databases, or replication and failover setup in depth.

## Before you start

- Ask for the version (`SELECT VERSION();`) and hosting. Features such as `EXPLAIN ANALYZE` (8.0.18+), instant `ADD COLUMN` (8.0.12+) and invisible indexes (8.0+) depend on it.
- For a slow query, ask for: the query, `SHOW CREATE TABLE` for each table, approximate row counts, and the `EXPLAIN` output. Ask the user to remove real customer values before sharing.
- For migrations, ask for table size, write rate, replication setup and any tools allowed in production.
- Never run writes or DDL against production yourself; hand the user the plan.

## Schema design

- Engine InnoDB, charset `utf8mb4` with a `utf8mb4_0900_ai_ci` or project-standard collation.
- Every table has a primary key. Prefer a compact, increasing key (`BIGINT UNSIGNED AUTO_INCREMENT`) because InnoDB clusters rows by primary key and every secondary index stores it. Random UUIDs as primary keys fragment inserts; if UUIDs are needed, store them as `BINARY(16)` with `UUID_TO_BIN(uuid, 1)`.
- Right-size types: `INT` vs `BIGINT`, `DECIMAL(p,s)` for money, `DATETIME` or `TIMESTAMP` (TIMESTAMP stops at 2038), `NOT NULL` with defaults where the value is always known.
- Foreign keys enforce integrity but add locking on writes; decide per table with the team.
- Use `JSON` columns sparingly; index fields from them with generated columns or functional indexes.

## Query tuning workflow

1. Find slow queries: the slow query log (`long_query_time`), or `performance_schema` digests, for example `SELECT * FROM sys.statement_analysis ORDER BY total_latency DESC LIMIT 10;`.
2. Run `EXPLAIN` (or `EXPLAIN FORMAT=TREE`). Read per table:
   - `type`: `const`, `eq_ref`, `ref`, `range` are good; `index` is a full index scan; `ALL` is a full table scan.
   - `key` (index used), `rows` (estimate), `filtered`.
   - `Extra`: `Using filesort`, `Using temporary` are costs; `Using index` means a covering index.
3. Run `EXPLAIN ANALYZE` on a replica or staging copy to see actual rows and time. It executes the query.
4. Fix in this order: rewrite the query, add or change an index, then change the schema.
   - Composite indexes follow the leftmost prefix rule. Put equality columns first, then the range or sort column: for `WHERE tenant_id = ? AND created_at > ? ORDER BY created_at`, use `(tenant_id, created_at)`.
   - Avoid functions on indexed columns in `WHERE` (`DATE(created_at) = ...`); rewrite as a range.
   - Avoid leading wildcards (`LIKE '%x'`).
   - Replace `OFFSET` pagination on large tables with keyset pagination (`WHERE id > ? ORDER BY id LIMIT 50`).
   - Select only needed columns to allow covering indexes.
5. Re-run `EXPLAIN` and time the query to confirm.
6. Drop unused or duplicate indexes (`sys.schema_unused_indexes`, `sys.schema_redundant_indexes`). Make an index invisible first (`ALTER TABLE t ALTER INDEX idx INVISIBLE`) to test the effect before dropping.

## Safe online migrations

1. Check what online DDL can do for the change. Ask for an explicit algorithm so MySQL errors instead of silently copying the table:
   ```sql
   ALTER TABLE orders ADD COLUMN note VARCHAR(255) NULL, ALGORITHM=INSTANT;
   ALTER TABLE orders ADD INDEX idx_tenant_created (tenant_id, created_at), ALGORITHM=INPLACE, LOCK=NONE;
   ```
   See the MySQL manual "Online DDL Operations" table for which changes support INSTANT, INPLACE or need COPY.
2. Every ALTER needs a brief metadata lock. A long-running transaction can block it, and then all queries on the table queue behind it. Set `lock_wait_timeout` low for the session and check for long transactions first.
3. For changes that need a table copy on a large, busy table, use gh-ost or pt-online-schema-change. Read the tool's docs for flags; run with its dry-run or no-execute option first, and throttle on replica lag.
4. Use expand and contract for renames and type changes: add the new column, write to both, backfill in batches, switch reads, then drop the old column in a later release.
5. Backfill in small batches by primary key range with a pause between batches, watching replica lag.
6. Have a rollback for each step and a fresh backup before starting.

## Checks / Common mistakes

- `utf8` in MySQL means utf8mb3; use `utf8mb4`.
- Index per column instead of one composite index.
- Running `EXPLAIN ANALYZE` on a heavy query in production.
- An ALTER without `ALGORITHM` that silently copies a huge table.
- Large single-transaction updates that bloat undo logs and lag replicas.

## Output

- Schema: `CREATE TABLE` statements with reasons for keys and types.
- Tuning: the plan reading, the change (index or rewrite), and before and after `EXPLAIN`.
- Migrations: a step-by-step plan with exact statements, checks between steps, and rollback.
