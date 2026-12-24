---
name: lakehouse-table-maintenance
description: Maintains Apache Iceberg and Delta Lake tables. Covers small-file compaction, snapshot and log expiry, VACUUM and orphan file removal, manifest rewrites, partition evolution, Z-ordering and clustering, and safe schema changes, using Spark SQL procedures and table properties. Use when a user mentions Iceberg or Delta tables that are slow, too many small files, storage growing, OPTIMIZE, VACUUM, expire_snapshots, rewrite_data_files, time travel retention, or changing a partition or column on a lakehouse table.
---

# Lakehouse Table Maintenance

Keeps Iceberg and Delta tables fast and storage under control without breaking readers or time travel.

## When to use

- Queries slow down from many small files.
- Storage keeps growing after deletes and updates.
- Setting up a scheduled maintenance job.
- Changing partitioning or columns on a live table.

## When not to use

- Hive tables without a table format; the operations below do not apply.
- Choosing between Iceberg and Delta for a new project.

## Before you start

- Table format and version (Iceberg spec v1/v2, Delta protocol version), engine and version (Spark, Databricks Runtime, Trino, Flink), and catalog (Glue, Hive Metastore, REST, Unity Catalog, Nessie).
- Who reads the table and how far back they time travel. Retention settings must cover the longest running query and any time travel need.
- Whether streaming writers are active. Maintenance and writers can conflict.
- Run first on a copy or a dev table. Expiry and vacuum delete files and cannot be undone.

## Workflow: Iceberg (Spark SQL)

Iceberg procedures need the Iceberg SQL extensions enabled in the Spark session. `cat` below is the catalog name.

1. **Inspect** with metadata tables:

   ```sql
   SELECT count(*), avg(file_size_in_bytes) FROM cat.db.events.files;
   SELECT * FROM cat.db.events.snapshots ORDER BY committed_at DESC;
   ```

2. **Compact data files:**

   ```sql
   CALL cat.system.rewrite_data_files(table => 'db.events');
   CALL cat.system.rewrite_data_files(
     table => 'db.events', strategy => 'sort', sort_order => 'event_date, user_id',
     where => 'event_date >= "2026-12-01"');
   ```

3. **Expire old snapshots** (deletes files no longer referenced by kept snapshots):

   ```sql
   CALL cat.system.expire_snapshots(
     table => 'db.events', older_than => TIMESTAMP '2026-12-01 00:00:00', retain_last => 10);
   ```

4. **Remove orphan files** left by failed writes. Use an `older_than` well past any running job; the default is several days for a reason.

   ```sql
   CALL cat.system.remove_orphan_files(table => 'db.events', older_than => TIMESTAMP '2026-12-17 00:00:00');
   ```

5. **Rewrite manifests** when planning is slow: `CALL cat.system.rewrite_manifests('db.events');`
6. **Partition evolution** changes the spec for new data only; old files keep their old layout:

   ```sql
   ALTER TABLE cat.db.events ADD PARTITION FIELD days(event_ts);
   ALTER TABLE cat.db.events DROP PARTITION FIELD event_date;
   ```

7. **Schema changes** (add, rename, drop, widen types) are metadata-only in Iceberg because columns are tracked by ID.

## Workflow: Delta Lake

1. **Inspect:** `DESCRIBE DETAIL db.events;` (numFiles, sizeInBytes) and `DESCRIBE HISTORY db.events;`.
2. **Compact:** `OPTIMIZE db.events;` or with a filter on partition columns: `OPTIMIZE db.events WHERE event_date >= '2026-12-01';` Add `ZORDER BY (user_id)` for data skipping on non-partition columns. On tables using liquid clustering (`CLUSTER BY`), run plain `OPTIMIZE` and do not Z-order.
3. **Vacuum** removes files no longer referenced and older than the retention threshold:

   ```sql
   VACUUM db.events DRY RUN;
   VACUUM db.events RETAIN 168 HOURS;
   ```

   The default threshold is 7 days. Going lower is blocked by a safety check unless disabled; do not disable it unless no reader or writer can be older than the new threshold.
4. **Retention properties:** `delta.deletedFileRetentionDuration` controls vacuum; `delta.logRetentionDuration` controls how long transaction log history (and time travel) is kept. Set both deliberately.
5. **Schema changes:** `ALTER TABLE ... ADD COLUMNS` is safe. Renaming or dropping columns needs column mapping (`'delta.columnMapping.mode' = 'name'`), which upgrades the table protocol; older readers may then fail. Changing partition columns means rewriting the table.

## Scheduling

- Compaction: daily or after large loads, scoped to recent partitions.
- Snapshot expiry or vacuum: daily or weekly, after compaction.
- Orphan file removal: weekly or less often.
- Run maintenance when writers are quiet, or rely on the format's optimistic concurrency and retry on conflict.

## Checks / Common mistakes

- Retention shorter than the longest query or time travel need breaks readers.
- Expiring snapshots without compaction does not fix small files; compaction without expiry does not free storage.
- Procedures and options differ by engine and version. Check the Iceberg "Spark Procedures" docs or the Delta Lake / Databricks docs for the installed version.
- Compare file count, average file size and a sample query time before and after.

## Output

- The maintenance SQL per table with chosen retention values and why.
- Before and after metrics (file count, average size, storage, query time).
- A schedule and any risk notes (protocol upgrades, readers affected).
