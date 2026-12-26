# PostgreSQL 14 Installation on Ubuntu

This runbook covers a package-based installation. PostgreSQL 14 may require the PostgreSQL Global Development Group (PGDG) APT repository, depending on the Ubuntu release.

## 1. Check the operating system

```bash
cat /etc/os-release
uname -r
```

## 2. Update package metadata

```bash
sudo apt update
```

Review available disk space before installing:

```bash
df -h
```

## 3. Add the official PostgreSQL repository (if PostgreSQL 14 is not available)

Follow the current instructions at https://www.postgresql.org/download/linux/ubuntu/ for your Ubuntu release. The standard PGDG setup uses the repository signing key and an APT source entry. Do not download keys or scripts from unofficial sources.

Then refresh package metadata:

```bash
sudo apt update
```

## 4. Install PostgreSQL 14

```bash
sudo apt install postgresql-14 postgresql-client-14 -y
```

## 5. Check the cluster

```bash
sudo pg_lsclusters
```

Expected example: version 14, cluster main, port 5432, status online. Actual values can differ.

## 6. Enable and start the service

```bash
sudo systemctl enable postgresql
sudo systemctl start postgresql
sudo systemctl status postgresql
```

## 7. Connect and verify

```bash
sudo -u postgres psql
```

Inside psql:

```sql
SELECT version();
\l
\q
```

## 8. Important notes

- On Debian/Ubuntu, `postgresql.service` is a wrapper service; individual clusters are managed by PostgreSQL cluster tooling.
- Do not expose port 5432 publicly. Restrict network access with security groups/firewalls and PostgreSQL authentication rules.
- Configure backups, monitoring, storage, memory, and access controls before treating a new instance as production-ready.
