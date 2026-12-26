# PostgreSQL Users and Roles

PostgreSQL roles can represent users (LOGIN) or groups (NOLOGIN).

## List roles

Inside psql:

```text
\du+
```

Or query:

```sql
SELECT rolname, rolsuper, rolcreatedb, rolcreaterole, rolcanlogin
FROM pg_roles
ORDER BY rolname;
```

## Create a group role and login role

```sql
CREATE ROLE app_readwrite NOLOGIN;
CREATE ROLE app_user LOGIN;
GRANT app_readwrite TO app_user;
```

Set or rotate credentials interactively in psql using:

```text
\password app_user
```

Do not embed real passwords in scripts, tickets, documentation, or Git commits.

## Grant database connection and schema access

```sql
GRANT CONNECT ON DATABASE companydb TO app_user;
GRANT USAGE ON SCHEMA app TO app_user;
```

## Change ownership (only with approval)

```sql
ALTER DATABASE companydb OWNER TO app_owner;
ALTER SCHEMA app OWNER TO app_owner;
```

Ownership changes can affect application and deployment behavior. Review dependencies first.

## Revoke access

```sql
REVOKE CONNECT ON DATABASE companydb FROM app_user;
REVOKE USAGE ON SCHEMA app FROM app_user;
```

Revoking privileges may break applications. Confirm impact and approval first.

## Inspect grants

```text
\l+
\dn+
\dp app.*
\du+
```

## Least-privilege guidance

- Avoid superuser for applications and routine DBA tasks.
- Separate object ownership from application login roles.
- Grant only required database, schema, table, and sequence privileges.
- Review inherited memberships and PUBLIC privileges periodically.
