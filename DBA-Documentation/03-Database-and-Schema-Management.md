# Database and Schema Management

Connect as an authorized administrative role:

```bash
sudo -u postgres psql
```

## Create a database

```sql
CREATE DATABASE companydb;
```

For a controlled owner:

```sql
CREATE ROLE app_owner LOGIN;
CREATE DATABASE companydb OWNER app_owner;
```

Set credentials using an approved secret-management process; do not put passwords in shell history or Git.

## Connect to the database

```bash
psql -d companydb
```

## Create a schema

```sql
CREATE SCHEMA app AUTHORIZATION app_owner;
```

## Create a table and insert sample rows

```sql
CREATE TABLE app.employees (
    employee_id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    employee_name TEXT NOT NULL,
    department TEXT,
    created_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

INSERT INTO app.employees (employee_name, department)
VALUES
    ('Asha', 'DBA'),
    ('Ravi', 'Engineering');
```

## Verify objects and data

Inside psql:

```text
\l
\c companydb
\dn+
\dt app.*
\d+ app.employees
SELECT * FROM app.employees;
```

## Useful database queries

```sql
SELECT datname FROM pg_database ORDER BY datname;

SELECT schemaname, tablename
FROM pg_tables
WHERE schemaname = 'app'
ORDER BY tablename;

SELECT pg_size_pretty(pg_database_size('companydb'));
```

## Production notes

- Confirm the intended database and owner before creating objects.
- Use schema-qualified object names in scripts.
- Avoid granting superuser to application accounts.
- Apply migrations through a reviewed deployment process.
