# Administrative

## Roles and Privileges

TACC/Greenplum SQL code for controlling user access: [here](https://github.com/UTHealthCHCD-TACC/uthealth-dw/blob/master/greenplum/dbadmin/permissions.sql)

TACC/Greenplum user list is in shared Google Drive UTHealthDB > TACC Data Warehouse - User List.xlsx

A nice guide on roles and privileges can be found in [official documentation](https://www.postgresql.org/docs/9.6/user-manag.html) as well as [here](https://www.postgresqltutorial.com/postgresql-administration/postgresql-grant/).

### Roles

When someone new starts, they need to be assigned a role, which makes managing access a lot easier, versus granting individual access. The different role levels are:

| Role_name | Permissions | Notes |
| ---- | --- | --- |
| uthealth_analyst | Read: all schemas / Write: dev, tableau | Default level of access for analysts |
| uthealth_dev | All uthealth_analyst permissions plus write permissions for data_warehouse, dw_staging, qa_reporting, reference_tables, conditions, and public | Level of access needed for anyone actively working on improvements to data_warehouse/conditions |
| uthealth_admin | All uthealth_dev permissions plus write permissions for raw data tables (Medicaid, Truven, etc.) | Level of access needed to load/modify raw data |
| superuser | all uthealth_admin privileges + ability to assign privileges | Access to most server functions, although cannot grant superuser access to another user; this level of access is granted sparingly |
| apcd_uthealth_analyst | Read access to  only optum_zip and data_warehouse schemas, write access to dev schema | Level of access granted to apcd team members for testing purposes |

Sql code to control permissions

``` sql
grant role_name to user_name; --Grants a role to a users
revoke role_name from user_name; --Revokes a role from a user
```

### Privileges

In the event that someone needs specific rights to a table, like just select, you can assign them using the `grant` statement:

``` sql
GRANT INSERT, UPDATE, DELETE
ON schema.table
TO username;
```

The full list of privileges in listed in the documentation above. Ideally, you would always be able

### When you make a table, remember to give permissions to it afterward.

If you make a table in the DW, you would want to assign ownership to the other developers:

```sql
alter table schema.table owner to uthealth_dev;
```

If you make a table someone else will be querying a lot, but not altering, use:

``` sql
grant select on schema.table to uthealth_analyst;
```

### Checking existing user roles

```sql
SELECT r.rolname, r.rolsuper, r.rolinherit,
  r.rolcreaterole, r.rolcreatedb, r.rolcanlogin,
  r.rolconnlimit, r.rolvaliduntil,
  ARRAY(SELECT b.rolname
        FROM pg_catalog.pg_auth_members m
        JOIN pg_catalog.pg_roles b ON (m.roleid = b.oid)
        WHERE m.member = r.oid) as memberof
, r.rolreplication
FROM pg_catalog.pg_roles r
WHERE r.rolname !~ '^pg_'
ORDER BY 1;
```

### Retiring user access

For users who have left, have a superuser use this code to change the owners of their tables to `uthealth_admin`.

```sql
select 'alter table ' || tablename || ' owner to uthealth_admin;'
from pg_tables
where tableowner = 'retired_username';
```
If they also happen to be the owners of schemas, this code should help:
```sql
select 'alter schema ' || schema_name || ' owner to uthealth_admin;'
from information_schema.schemata
where schema_owner = 'retired_username';
```
