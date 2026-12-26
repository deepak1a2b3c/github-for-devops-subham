# Create a PostgreSQL Read-Only User

Example database: `companydb`; schema: `app`; role: `app_readonly`.

Run commands as a role authorized to grant privileges.

## 1. Create a login role

```sql
CREATE ROLE app_readonly LOGIN;
```

Set the password interactively:

```text
\password app_readonly
```

Use your organization's secret manager for credential storage and rotation.

## 2. Allow database connection

```sql
GRANT CONNECT ON DATABASE companydb TO app_readonly;
```

## 3. Allow schema access

Connect to the target database:

```text
\c companydb
```

Then:

```sql
GRANT USAGE ON SCHEMA app TO app_readonly;
```

## 4. Grant SELECT on existing tables

```sql
GRANT SELECT ON ALL TABLES IN SCHEMA app TO app_readonly;
```

## 5. Set default privileges for future tables

Default privileges apply to objects created by the specified owner role. Repeat for every role that creates tables in this schema.

```sql
ALTER DEFAULT PRIVILEGES FOR ROLE app_owner
IN SCHEMA app
GRANT SELECT ON TABLES TO app_readonly;
```

If tables are created by `admin`, and that role owns the objects, configure the default privileges for `admin` instead.

## 6. Verify permissions

```sql
SELECT has_database_privilege('app_readonly', 'companydb', 'CONNECT');
SELECT has_schema_privilege('app_readonly', 'app', 'USAGE');
SELECT has_table_privilege('app_readonly', 'app.employees', 'SELECT');
```

Test by connecting as the read-only user and running SELECT. Also verify that INSERT, UPDATE, and DELETE are denied.

## 7. Important security checks

- Do not grant INSERT, UPDATE, DELETE, TRUNCATE, CREATE, or ownership to this role.
- Review inherited role memberships and PUBLIC grants; a direct SELECT-only grant does not neutralize privileges inherited elsewhere.
- Sequences and functions have separate privileges; grant only if required.
- Row-level security policies may further restrict visible rows.
- Test with a dedicated session before production rollout.
