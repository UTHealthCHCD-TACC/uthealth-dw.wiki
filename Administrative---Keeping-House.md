# Administrative

## Roles and Privileges

A nice guide on roles and privileges can be found in [official documentation](https://www.postgresql.org/docs/9.6/user-manag.html) as well as [here](https://www.postgresqltutorial.com/postgresql-administration/postgresql-grant/). 

### Roles

When someone new starts, they need to be assigned a role, which makes managing access a lot easier, versus granting individual access. For those not editing the `data_warehouse` schema or the raw data schemas, we use `uthealth_analyst`. This person would primarily be selecting from schemas and tables and creating tables in `dev`. So, for a new person, when they start, you (whoever is uthealth_dev or superuser) would want to:

``` sql
grant uthealth_analyst to newpersonusername;
```

If the person is going to be working on ETL, you may want them to use the `uthealth_dev` role. 

``` sql
grant uthealth_dev to newpersonusername;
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


