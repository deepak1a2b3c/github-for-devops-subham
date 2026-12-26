# PostgreSQL Production Troubleshooting Runbook

Use this workflow during incidents. Follow your organization's incident, escalation, and change-management process.

## 1. Confirm scope

Record:
- Environment and host/cluster
- Database and affected application
- Start time and symptoms
- Error message and recent changes
- Business impact and incident/ticket reference

Do not paste secrets or customer data into tickets or Git.

## 2. Check service and cluster

```bash
sudo systemctl status postgresql
sudo pg_lsclusters
sudo journalctl -u postgresql --since "30 minutes ago"
```

## 3. Check disk and memory

```bash
df -h
df -i
free -h
uptime
```

A full filesystem can prevent PostgreSQL from writing WAL, logs, or data. Do not delete files from PGDATA or pg_wal manually.

## 4. Check connectivity

```bash
sudo ss -lntp | grep 5432
pg_isready -h 127.0.0.1 -p 5432
```

Check routing, firewall/security-group rules, DNS, `listen_addresses`, and `pg_hba.conf` as applicable. Avoid opening the database to the public internet.

## 5. Check sessions and long-running queries

Use the queries in [PostgreSQL Monitoring](07-PostgreSQL-Monitoring.md). Identify blockers and coordinate with the application owner before cancelling or terminating sessions.

## 6. Check logs

Review PostgreSQL logs and system journal around the incident start time. Look for authentication failures, out-of-memory events, disk errors, checkpoint/WAL errors, deadlocks, and configuration parse errors.

## 7. Before making a change

- Determine root cause and expected impact.
- Confirm backup/recovery readiness.
- Obtain required approval.
- Prefer the smallest reversible change.
- Capture current configuration and relevant metrics.
- Communicate expected impact and rollback plan.

## 8. After recovery

- Verify database readiness and application connectivity.
- Confirm replication and backup health where applicable.
- Monitor CPU, memory, connections, latency, and errors.
- Document root cause, timeline, remediation, and follow-up actions.

## Never do these without a reviewed recovery plan

- Delete files inside PGDATA or `pg_wal`.
- Run `initdb` against an existing data directory.
- Run `VACUUM FULL` on a busy production table without impact analysis.
- Restart production PostgreSQL as a first troubleshooting step.
- Terminate backend processes indiscriminately.
