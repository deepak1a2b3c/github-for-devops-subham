# PostgreSQL Logical Backup and Restore

This guide covers logical backups with `pg_dump` and `pg_restore`. For production, also design and test physical backups and point-in-time recovery (PITR) using a supported backup/WAL archiving solution.

## 1. Create a custom-format database backup

```bash
pg_dump -Fc -d companydb -f companydb_$(date +%F).dump
```

Run as a role with sufficient read privileges. Use secure authentication such as a protected .pgpass file or approved secret manager; do not put passwords in command-line arguments.

## 2. Verify the dump archive

```bash
pg_restore --list companydb_YYYY-MM-DD.dump | head
```

A successful listing is a basic integrity check, not a complete restore test.

## 3. Restore to a new test database

```bash
createdb companydb_restore_test
pg_restore --verbose --no-owner --dbname=companydb_restore_test companydb_YYYY-MM-DD.dump
```

Adjust ownership and privilege options to match your recovery requirements.

## 4. Verify restored data

```bash
psql -d companydb_restore_test -c "SELECT count(*) FROM app.employees;"
```

Also verify schemas, extensions, roles, permissions, application behavior, and important business data.

## 5. Plain SQL backup

```bash
pg_dump -d companydb -f companydb.sql
```

Restore:

```bash
psql -d companydb_restore_test -f companydb.sql
```

## Production requirements

- Define RPO and RTO with service owners.
- Encrypt backups at rest and in transit.
- Restrict backup access and retention.
- Store backups separately from the database host/account where possible.
- Monitor backup completion and storage capacity.
- Perform scheduled restore drills; an untested backup is not a proven recovery plan.
- Never commit backup files or production data to Git.
