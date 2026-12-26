# PostgreSQL Monitoring Queries

Run read-only monitoring queries first. Some statistics are cumulative since the last reset or server start.

## Active sessions

```sql
SELECT pid, usename, datname, application_name, client_addr,
       state, wait_event_type, wait_event,
       now() - query_start AS query_duration,
       left(query, 300) AS query
FROM pg_stat_activity
WHERE state <> 'idle'
ORDER BY query_start;
```

## Sessions running longer than five minutes

```sql
SELECT pid, usename, datname, now() - query_start AS duration,
       wait_event_type, wait_event, left(query, 300) AS query
FROM pg_stat_activity
WHERE state = 'active'
  AND query_start < now() - interval '5 minutes'
ORDER BY query_start;
```

## Idle in transaction

```sql
SELECT pid, usename, datname,
       now() - xact_start AS transaction_age,
       state, left(query, 300) AS last_query
FROM pg_stat_activity
WHERE state = 'idle in transaction'
ORDER BY xact_start;
```

## Database size

```sql
SELECT datname, pg_size_pretty(pg_database_size(datname)) AS size
FROM pg_database
ORDER BY pg_database_size(datname) DESC;
```

## Table size

```sql
SELECT schemaname, relname,
       pg_size_pretty(pg_total_relation_size(
           format('%I.%I', schemaname, relname)::regclass
       )) AS total_size
FROM pg_stat_user_tables
ORDER BY pg_total_relation_size(
    format('%I.%I', schemaname, relname)::regclass
) DESC;
```

## Connection count

```sql
SELECT count(*) AS current_connections
FROM pg_stat_activity;

SHOW max_connections;
```

## Lock inspection

```sql
SELECT a.pid, a.usename, a.state, l.locktype,
       l.mode, l.granted, a.wait_event_type, a.wait_event,
       left(a.query, 200) AS query
FROM pg_locks l
JOIN pg_stat_activity a ON a.pid = l.pid
ORDER BY l.granted, a.pid;
```

## OS-level checks

```bash
uptime
free -h
df -h
df -i
vmstat 1 5
iostat -xz 1 5
```

Install `sysstat` if `iostat` is unavailable.

## Monitoring checklist

- CPU, memory, swap, disk capacity, disk latency, and IOPS
- Connection count and connection saturation
- Long-running queries and idle-in-transaction sessions
- Lock waits and deadlocks
- Replication lag and WAL/archive health (where applicable)
- Autovacuum progress and dead tuples
- Backup success and restore-test status
