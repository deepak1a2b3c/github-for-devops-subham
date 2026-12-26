# DBA Documentation

Practical PostgreSQL and Linux DBA runbooks for Ubuntu environments.

## Contents

1. [PostgreSQL 14 Installation](01-PostgreSQL-14-Installation.md)
2. [PostgreSQL Service Management](02-PostgreSQL-Service-Management.md)
3. [Database and Schema Management](03-Database-and-Schema-Management.md)
4. [Users and Roles](04-User-and-Role-Management.md)
5. [Create a Read-Only User](05-Read-Only-User-Creation.md)
6. [VACUUM and ANALYZE](06-VACUUM-and-ANALYZE.md)
7. [PostgreSQL Monitoring](07-PostgreSQL-Monitoring.md)
8. [Backup and Restore](08-Backup-and-Restore.md)
9. [Linux DBA Commands](09-Linux-DBA-Commands.md)
10. [Production Troubleshooting](10-Production-Troubleshooting.md)

## Safety principles

- Confirm the host, environment, database, and change approval before making changes.
- Prefer read-only diagnostic queries first.
- Take and verify backups before risky maintenance or data changes.
- Test commands in development/staging before production.
- Avoid running disruptive commands during peak traffic without an approved plan.
- Never commit passwords, tokens, private keys, production connection strings, or customer data to Git.

> Commands are examples. Adjust names, paths, versions, and access controls to your environment.
