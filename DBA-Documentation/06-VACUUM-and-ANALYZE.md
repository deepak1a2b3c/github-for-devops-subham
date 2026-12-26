# PostgreSQL VACUUM and ANALYZE

## What VACUUM does

PostgreSQL uses MVCC. UPDATE and DELETE leave obsolete row versions that can later be reclaimed. VACUUM makes dead-tuple space reusable and helps prevent transaction ID wraparound.

## Check table statistics

```sql
SELECT schemaname, relname, n_live_tup, n_dead_tup,
       last_vacuum, last_autovacuum,
       last_analyze, last_autoanalyze
FROM pg_stat_user_tables
ORDER BY n_dead_tup DESC;
```

These statistics are estimates, not exact row counts.

## Run ANALYZE

```sql
ANALYZE app.employees;
```

ANALYZE updates planner statistics used to choose query plans.

## Run standard VACUUM

```sql
VACUUM (VERBOSE, ANALYZE) app.employees;
```

Standard VACUUM is generally suitable for routine online maintenance, but it still consumes I/O and CPU. Schedule and monitor it appropriately.

## VACUUM FULL caution

```sql
VACUUM FULL app.employees;
```

Do not run VACUUM FULL casually in production. It rewrites the table and takes an ACCESS EXCLUSIVE lock, which blocks concurrent access. It also requires additional disk space.

## Check database vacuum settings

```sql
SHOW autovacuum;
SHOW autovacuum_vacuum_threshold;
SHOW autovacuum_vacuum_scale_factor;
```

## Operational guidance

- Keep autovacuum enabled unless there is a documented reason otherwise.
- Investigate long-running transactions and replication slots if dead tuples are not being cleaned.
- Monitor disk usage, I/O, locks, and application latency during maintenance.
- Do not terminate vacuum workers without understanding the cause and impact.
