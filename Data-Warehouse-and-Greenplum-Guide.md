# Users Guide

## Preliminaries

CHCD uses a data warehousing tool at TACC called [Greenplum](https://greenplum.docs.pivotal.io/6-20/main/index.html) which uses PostgresSQL. You can read about it here. Greenplum has some quicks that other databases do not. It uses PostgresSQL version 9.4. I STRONGLY suggest you read the [documentation](https://www.postgresql.org/docs/9.4/)! Yet again, please read the documentation. If you haven't read the documentation, please go read it. If you don't think you need to read documentation or read tutorials, perhaps rethink that position. If you read manuals and documentation and read tutorials, people will think you're smart. Using the data_warehouse / the rest of Greenplum can be very powerful, but you need to know the quirks, otherwise you will sit there wondering why this isn't as fast as that other database you used.


## Data Sources

Greenplum encompasses two main components:

* Data Warehouse: this is a normalized database of optum, truven, medicare, and medicaid data. All data has been transformed into one table structure
* Schemas for individual data sources: these are schemas with all years appended for optum, truven, medicare_texas, medicare_national, and medicaid. 

## PostgesSQL

### Learn more about PostgresSQL (free resources)

* [Offical documentation](https://www.postgresql.org/docs/9.4/index.html)
* [PgExercises](https://pgexercises.com/)
* [PostgresSQL Tutorial Dot Com](https://www.postgresqltutorial.com/)
* [This Youtube Course With Advanced Stuff and a Guy Who Loves Star Wars](https://www.youtube.com/playlist?list=PL1XF9qjV8kH12PTd1WfsKeUQU6e83ldfc)
* [Coursera](https://www.coursera.org/specializations/postgresql-for-everybody#courses_)
* [Mode.com](https://mode.com/sql-tutorial/)
* [UTHealth Free Linked In Learning Courses](https://med.uth.edu/blog/2020/03/24/uthealth-launches-linkedin-learning/)

_Just_ reading tutorials doesn't do you a whole lot of good. Type stuff out. 

### PostgresSQL Quirks

PostgresSQL is a very powerful SQL dialect, but you have to know a few things. If you write a query you might write elsewhere and it's going slow and you blame PostgresSQL, you are probably doing something wrong. And it's not your fault! 

### Analyze / Vacuuming

When you make a table in PostgresSQL, in order to use it efficiently, you need to give the table statistics so it knows what's going on when it joins to another table. You may be joining or searching billions of rows. You cannot expect it to run fast if the database doesn't know what's going on. To do this, we use `vacuum` and `analyze`. Say you make a table (don't worry about the distributed by clause, we'll get to that):

``` sql
create table dev.my_super_big_table as
select uth_member_id, uth_claim_id
  from datawarehouse.claim_detail
  where data_source = 'mdcd'
  distributed by (uth_member_id);
```

There are a lot of rows here! Before you start using the table, analyze the table:

``` sql
analyze dev.my_super_big_table;
```

This should run pretty fast. Now, the database knows who is where and can perform joins or any other operations faster. If you make updates to a table, such as (you don't actually have to do this query):

``` sql
update dev.my_super_big_table
   set uth_member_id = 11111
 where uth_member_id between 2222 and 3333;

```

You need to vacuum the table. You can read about vacuuming here. But, in short, vacuum tells the table to clean up any changes and figure out what's going on.

``` sql
vacuum analyze dev.my_super_big_table;
```

If a table is running REALLY slow when you
```sql
select * from dev.blah;
```
you may need to vacuum it.

## Making Tables

### Distribution Keys

Greenplum is weird. It's open source, and there's not a whole lot of documentation on it. Whereas other SQL Dialects use indexes (which PostgresSQL does too), Greenplum is a distributed system that makes queries faster by deciding where to store data physically. When you give it a distribution key, you're telling it to store something in a certain way on one of many databases working in parallel. 

Typically whatever your join key is, which is usually a member id or claim id, is what you want to distribute on. By default, the tables in the data_warehouse schema are distributed by uth_member_id, but if you are making lots of temporary tables, as you may need to with this much data, you'll want to distribute your temporary tables if they have a lot of data. If you do not specify a distribution key, Greenplum will "randomly" distribute it, which will make your query slower (depending on the size of the table). This is not so much as issue with small tables, but it's good to get in the habit!

``` sql
  create table dev.my_fake_enrollment_table as
  select uth_member_id, age_derived
    from data_warehouse.member_enrollment_yearly
    where age_derived between 5 and 45
  distributed by (uth_member_id);

  create table dev.my_fake_claims_table_er_visits as
  select uth_member_id
   from data_warehouse.claim_detail
   where revenue_cd = '0450'
   distributed by (uth_member_id);

select *
  from dev.my_fake_enrollment_table a
  inner join data_warehouse.claim_detail b
  on a.uth_member_id = b.uth_member_id;
```
The database will be much happier with this. In general, if you're finding yourself joining on keys with lots of functions such as :
``` sql
select *
from dev.blah_blah a
join dev.blah_blah_blah b
  on (src_member_id || fst_dt::text)::numeric = (b.member_id_src::text|| date::text)::numeric;
```
something is wrong with your query, and you will sit there wondering why it doesn't work. Thinks about how to make your tables fast. You are querying BILLIONS of claims and Greenplum is a fast database, but you have to help it out!

### Cleaning up your Tables

If you are new to the uthealth database, you will most likely be using the dev schema. This is the place where you will store all your temporary tables. Please note, the word temporary implies that it goes away, and dev gets VERY FULL and space is limited, so please delete your tables when you are done with them. If you have a script with 
``` sql
dev.my_working_temp1
dev.my_working_temp2
dev.my_working_temp3
dev.tableiactuallyneed
```
after you make your final table, remember to 
```sql
drop table if exists dev.my_working_temp1;
drop table if exists dev.my_working_temp2;
drop table if exists dev.my_working_temp2;
```

If you know that you will not need the table outside of your current session, you can `create temporary table` and Greenplum will drop your table outside of your current session. So, if you have lots of working tables that you run together in one script to make one final table in the end, you may be better off using temp tables.

``` sql
create temporary table dev.mytemptable  
	 select uth_member_id, data_source, race
	   from dev.table 
	distributed by (uth_member_id);
```

If you put it in the script... we won't have to bother you about it later! Everyone is happy. 

### Compression
If you are making a large table, you may need to add compression so as to not take up too much space on the server. Read more about compression [here](https://gpdb.docs.pivotal.io/6-6/admin_guide/ddl/ddl-storage.html). If you are doing analytic type queries, use `orientation=column`. If you are going to be making a lot of updates to the table use `orientation=row`. Basically, if you are going to be make a table more than 5-10GB, please compress it. A compressed table with `compresslevel=5` can be 10x smaller than the uncompressed table.  


``` sql
create table dev.thisisabigtable  
with (
		appendonly=true, 
		orientation=row, 
		compresstype=zlib, 
		compresslevel=5 
	 ) as
	 select uth_member_id, data_source, race
	   from dev.table 
	distributed by (uth_member_id);
```
	 

### Granting Access for Shared Tables
If you are making a table other people will need to access, you need to grant them access. For example, if I'm making something that is a table commonly shared, I need to:
```sql 
grant select
ON dev.table_i_want_to_share
TO uth_analyst;
```
You may want someone to have more rights to a table than `select`, in that case:
``` sql
GRANT INSERT, UPDATE, DELETE
ON dev.table_i_want_to_share
TO uth_analyst;
```
There are all sorts of things to grant. Read about that [https://www.postgresqltutorial.com/postgresql-administration/postgresql-grant/](here).

## psql

`psql` is a command line interface to PostgresSQL. You can use it run multiple files in a sequence or do bulk export/import of .csv's. You can read more about it [here](https://dataschool.com/learn-sql/export-to-csv-from-psql/). Importing a .csv in DBeaver can take hours and make it so you can't do anything in the program while it sits there. You can use `psql` to import .csv or other text files a LOT faster. 11 million rows in 10 minutes is a lot better than 45 minutes for 100,000 rows in DBeaver. You can also just use it to write SQL. **NOTE: You need psql to be in your `$PATH` environment variable on Windows, so if you get an error, like command not found, you probably need Adriana to add it to your `$PATH`.**

#### Connecting Basic
In Windows, open up command prompt and type:
``` sql
psql -h greenplum01.corral.tacc.uth.edu -d uthealth -U [username] -W
```
It will prompt you for a password. You will get a connection message and it will open up a prompt, where you can execute regular commands or particular `psql` specific commands.

#### Exporting 
This is the basic usage for a csv file. 
``` sql
\copy  dev.table to 'A:\folder\folder\folder\table.csv' delimiter ',' csv header; 
```

#### Importing 
Note that a table has to exist before you can import. 
``` sql
\copy  dev.table from 'A:\folder\folder\folder\table.csv' delimiter ',' csv header; 
```
#### Bulk CSV Uploads 

If I have multiple files I would like to upload, I can store multiple `\copy` commands in a `.psql` file and call that command from the command prompt. That way I don't need to call `\copy` repeatedly. Let's assume I have made this table in the database:

``` sql 
create table dev.psql_csv_test (
id_test text null,
amt int null
);
```

Inside notepad, I can write (with whatever your actual file directories are, of course):
```
\copy  dev.psql_csv_test from 'O:\github\uthealth-dw\greenplum\datawarehouse\scratch\psqltest\psql-test-1.csv' delimiter ',' csv header;
\copy  dev.psql_csv_test from 'O:\github\uthealth-dw\greenplum\datawarehouse\scratch\psqltest\psql-test-2.csv' delimiter ',' csv header;
\copy  dev.psql_csv_test from 'O:\github\uthealth-dw\greenplum\datawarehouse\scratch\psqltest\psql-test-3.csv' delimiter ',' csv header;
```
and save that as `psql-csv-test.psql`. I can them open the command prompt and run: 
```
psql -h greenplum01.corral.tacc.utexas.edu -d uthealth -U [username] -W -f "O:\github\uthealth-dw\greenplum\datawarehouse\scratch\psqltest\psql-csv-test.psql"
```
and it will execute all 3 copy commands. It will prompt you for your password, so that's normal. If you wanted to bulk export, you would just use `to` instead of `from` inside your psql commands inside the `.psql` file. 


#### Batch File Running 

Getting files to work on Windows is kind of quirky, so you may need to mess with your paths depending on where your files are. For example, putting the `.csv` files in single qoutes works in the previous section, while to get bulk files running, there needs to be forward slashes. Please note, if you have spaces in your folder structure, the below will not work and you may need to mess with the qoutes. Better yet, do not use spaces in your folder paths (ever!). 

Every `\i` and then file is a file that will be executed. In a text editor, write:
```
\i /github/uthealth-dw/greenplum/datawarehouse/scratch/psqltest/01-test-psql.sql
\i /github/uthealth-dw/greenplum/datawarehouse/scratch/psqltest/02-test-psql.sql
\i /github/uthealth-dw/greenplum/datawarehouse/scratch/psqltest/03-test-psql.sql
```
I would save that in `psql-run-scripts-test.psql` and then at the command prompt, run:
`psql -h greenplum01.corral.tacc.utexas.edu -d uthealth -U [username]-W -f "\github\uthealth-dw\greenplum\datawarehouse\scratch\psqltest\psql-run-scripts-test.psql"`, be prompted for my password. You may get some warnings, but you can mostly ignore those, depending on what they are. These were test scripts, so i did not include a `distributed by` clause. Now, if I was making big tables that didn't have a distribution key, I may want to pay attention to that warning. 

```
psql:/github/uthealth-dw/greenplum/datawarehouse/scratch/psqltest/01-test-psql.sql:1: NOTICE:  table "testing_psql_file1" does not exist, skipping
DROP TABLE
psql:/github/uthealth-dw/greenplum/datawarehouse/scratch/psqltest/01-test-psql.sql:5: NOTICE:  Table doesn't have 'DISTRIBUTED BY' clause. Creating a NULL policy entry.
psql:/github/uthealth-dw/greenplum/datawarehouse/scratch/psqltest/01-test-psql.sql:5: NOTICE:  One or more columns in the following table(s) do not have statistics: reference_tables.ref_cms_icd_cm_codes
HINT:  For non-partitioned tables, run analyze <table_name>(<column_list>). For partitioned tables, run analyze rootpartition <table_name>(<column_list>). See log for columns missing statistics.
SELECT 10
ANALYZE
psql:/github/uthealth-dw/greenplum/datawarehouse/scratch/psqltest/02-test-psql.sql:3: NOTICE:  One or more columns in the following table(s) do not have statistics: reference_tables.ref_cms_icd_cm_codes
HINT:  For non-partitioned tables, run analyze <table_name>(<column_list>). For partitioned tables, run analyze rootpartition <table_name>(<column_list>). See log for columns missing statistics.
INSERT 0 100
ANALYZE
psql:/github/uthealth-dw/greenplum/datawarehouse/scratch/psqltest/03-test-psql.sql:3: NOTICE:  One or more columns in the following table(s) do not have statistics: reference_tables.ref_cms_icd_cm_codes
HINT:  For non-partitioned tables, run analyze <table_name>(<column_list>). For partitioned tables, run analyze rootpartition <table_name>(<column_list>). See log for columns missing statistics.
INSERT 0 200
ANALYZE
```
Notice, this will commit every script. If you want to make custom transaction blocks, you can use `BEGIN;` and `COMMIT;` before and after desired files.
```
BEGIN;
\i /github/uthealth-dw/greenplum/datawarehouse/scratch/psqltest/01-test-psql.sql
\i /github/uthealth-dw/greenplum/datawarehouse/scratch/psqltest/02-test-psql.sql
\i /github/uthealth-dw/greenplum/datawarehouse/scratch/psqltest/03-test-psql.sql
COMMIT;
```
You can also run multiple scripts by specifying `-f` each time and the file at the command prompt. 
```
psql -h greenplum01.corral.tacc.utexas.edu -d uthealth -U [username] -W -f "O:\github\uthealth-dw\greenplum\datawarehouse\scratch\psqltest\01-test-psql.sql" -f "O:\github\uthealth-dw\greenplum\datawarehouse\scratch\psqltest\02-test-psql.sql" -f "O:\github\uthealth-dw\greenplum\datawarehouse\scratch\psqltest\03-test-psql.sql"
```
#### Bonus: Using Metadata Tables To write bulk export Scripts

Postgres has a number of metadata tables that can be very useful for trying to "automate" tasks, even if the automation actually means generating text for you to copy paste somewhere else. We'll call that "automation" in a pinch. Full details of how you can use information schemas and "dynamic" SQL in general to generate queries is here: , but for now, here is a specific example specific to writing a query to export a bunch of tables to .csv without having to individually write out each `\copy` command.

Because there are escaped characters, it looks different than it will in a sql program.

``` sql
select '\copy ' || 
       table_schema || '.' || table_name ||
       ' to ' || '''' || 
       'A:\Users\jwozny\extracts\matasjl\extracts\csv\12-1-2022\' || table_name  || '.csv' ||
       '''' || ';'
  from information_schema."tables" 
 where table_schema = 'dev'
   and table_name like '%preg%' 
   and table_name like '%jw%'
 order by table_name ;
````

This generated the following nice output:

```
\copy dev.jw_preg_co_enrollment to 'A:\Users\jwozny\extracts\matasjl\extracts\csv\12-1-2022\jw_preg_co_enrollment.csv';
\copy dev.jw_preg_confinement_2008 to 'A:\Users\jwozny\extracts\matasjl\extracts\csv\12-1-2022\jw_preg_confinement_2008.csv';
\copy dev.jw_preg_confinement_2009 to 'A:\Users\jwozny\extracts\matasjl\extracts\csv\12-1-2022\jw_preg_confinement_2009.csv';
\copy dev.jw_preg_confinement_2010 to 'A:\Users\jwozny\extracts\matasjl\extracts\csv\12-1-2022\jw_preg_confinement_2010.csv';
\copy dev.jw_preg_confinement_2011 to 'A:\Users\jwozny\extracts\matasjl\extracts\csv\12-1-2022\jw_preg_confinement_2011.csv';
\copy dev.jw_preg_confinement_2012 to 'A:\Users\jwozny\extracts\matasjl\extracts\csv\12-1-2022\jw_preg_confinement_2012.csv';
\copy dev.jw_preg_confinement_2013 to 'A:\Users\jwozny\extracts\matasjl\extracts\csv\12-1-2022\jw_preg_confinement_2013.csv';
\copy dev.jw_preg_confinement_2014 to 'A:\Users\jwozny\extracts\matasjl\extracts\csv\12-1-2022\jw_preg_confinement_2014.csv';
\copy dev.jw_preg_confinement_2015 to 'A:\Users\jwozny\extracts\matasjl\extracts\csv\12-1-2022\jw_preg_confinement_2015.csv';
\copy dev.jw_preg_confinement_2016 to 'A:\Users\jwozny\extracts\matasjl\extracts\csv\12-1-2022\jw_preg_confinement_2016.csv';
\copy dev.jw_preg_confinement_2017 to 'A:\Users\jwozny\extracts\matasjl\extracts\csv\12-1-2022\jw_preg_confinement_2017.csv';
\copy dev.jw_preg_confinement_2018 to 'A:\Users\jwozny\extracts\matasjl\extracts\csv\12-1-2022\jw_preg_confinement_2018.csv';`
...
...
```
I can paste that into a sql file and run from psql, with the instructions given above. And now I've successfully created a large number of csv files without having to durdle with DBeaver. 

<img src="https://user-images.githubusercontent.com/64114008/205320791-1d3292ee-a8ae-4cc9-b9c1-ec731a87a467.png" width="400">

Importing is just a matter of changing `to` to `from`. There are more directions about using queries to generate SQL statements here:  

## Connecting from other programs

Stat programs are great for doing statistics, not processing giant amounts of data. But, the benefit of connecting to the database from a Stats program is that you can use the connection to run data intensive operations IN THE DATABASE, and store your smaller query results in an object in the stats program. For example, instead of running a query in DBeaver, waiting for it to export to CSV, and then importing your .csv to R every time you want to re-run your analysis, and then doing that again if the query changes, you can just run the SQL file or command from a stats program and pull the results right into your data frame or whatever it is you are using. Make your life easier! 

### ODBC Connections

### SAS

With SAS, you will need to manually enter your password (need to confirm this) to connect to the database. This assumes you have ODBC connections set up, which is covered (need link here)
```
libname src greenplm dsn=GreenplumSAS user=tacc_username password=tacc_password schema=table_name; 
```


### R

These instructions presuppose that you have an account set up with [TACC](https://portal.tacc.utexas.edu/) and have access to the SPH servers (4, 5, and 6). This code MUST be run from an R session on one of the servers, or else connection will not succeed.

The required packages for connecting to data_warehouse in R are [RPostgres](https://cran.r-project.org/web/packages/RPostgres/index.html) (for creating the connection) and [DBI](https://dbi.r-dbi.org/) (for server communication functions), but an important consideration is password management. You should NEVER hard-code your password into any document, including code! Note that the code below uses [pacman](https://cran.r-project.org/web/packages/pacman/index.html) for easy package management.

Here are two options for password management:

#### USING [RSTUDIOAPI](https://cran.rstudio.com/web/packages/rstudioapi/index.html) (asks for password every time but requires no setup)

To connect to TACC using a password prompt, repace `your_username` in the following code with your TACC username. When the code runs, a window will pop up asking for your TACC password.

```R

#installing and loading required packages
if (!require("pacman")) install.packages("pacman")
pacman::p_load(RPostgres, DBI, rstudioapi)

#creating the connection
tac <- dbConnect(RPostgres::Postgres(),
                 dbname = "uthealth",
                 user = "your_username", #CHANGE THIS TO YOUR USERNAME
                 password = rstudioapi::askForPassword("Password"),
                 host = "greenplum01.corral.tacc.utexas.edu")
				 
```

#### USING [KEYRING](https://cran.r-project.org/web/packages/keyring/index.html) (saves password to OS)

Keyring is a platform-independent package (works for R and Python, among others) that stores passwords to the operating system's credential store. More information can be found [here](https://cran.r-project.org/web/packages/keyring/index.html)

To use it, insert your TACC username and password (not UTH username/password) in the `key_set_with_value()` function. This code only needs to be run ONCE per user per server (i.e. server 4, 5, or 6). After running, you can edit the username/password fields back to default or delete it from your code altogether.

After you run `key_set_with_value()`, `dbConnect()` should run without any input necessary.

```R
#installing and loading required packages
if (!require("pacman")) install.packages("pacman")
pacman::p_load(RPostgres, DBI, keyring)

#save password with Keyring
key_set_with_value(service = "Greenplum", 
                   username = "your_username", #replace with your username
                   password = "your_supersecure_password") #replace with your password


#Connect to Greenplum
tac <- dbConnect(RPostgres::Postgres(),
                 dbname = "uthealth",
                 user = "your_username",
                 password = key_get("Greenplum", "your_username"),
                 host = "greenplum01.corral.tacc.utexas.edu")

```

##### Useful DBI functions: (full documentation [here](https://dbi.r-dbi.org/reference/))

```R

#dbGetQuery is preferred over dbSendQuery as it clears results after query executes
dbGetQuery(tac, 'select * from dev.test_table;')

#Use this for inserts, updates, etc. Returns number of rows affected
dbExecute(tac, 'insert into dev.test_table ...;')

#write a dataframe from R to a table
dbWriteTable(tac, SQL("dev.test_table"), my_dataframe)
#note that use of the SQL function allows writing a table to a specific schema
#omitting it writes the table to to the default schema, which is gis

#disconnect from server
if (dbIsValid(tac)) {dbDisconnect(tac)}

```

#### Notes
The most frequent error encountered is primarily due to TACC autodisconnecting after a certain amount of inactivity. Just connect again.

You CAN connect to TACC through `odbc`, although it is not recommended, as writing tables is extremely slow through an `odbc` connection.

### Python

Just like in R, there are several modules/packages thats allows us to connect to databases such as [pyodbc](https://github.com/mkleehammer/pyodbc) and [Psycopg](https://www.psycopg.org/docs/) with ```pyodbc``` having similar functionality to ```odbc```. Before explaining how to connect to databases, we need to first discuss how to set up the Python environment with the appropriate packages using [Anaconda](https://www.anaconda.com/). 

#### Anaconda

If you are not familiar with Anaconda, Anaconda is a package manager typically used for any sort of data science and data analysis task for ```Python``` and some other languages such as ```R```. Anaconda is already installed in all of the terminal servers, so the only thing we need to do is create our own environment with the packages we will be using. 

##### Environments

While Anaconda already comes installed with a base environment, this environment is shared with all other users which can cause dependency issues if we try modifying this environment. Anaconda does allow users to create their own Python environment by going into the command line and running the following command

```
conda create --name ENV_NAME
```

Once we run this command, we create an environment using the default environment configuration set up by Anaconda. This means that the environment will install the Python version that was included with Anaconda along with multiple data analysis packages such as ```numpy```, ```pandas```, and ```jupyter```. This environment is also stored locally into your user profile in the connected terminal server, meaning that no other user should have access to your environment and you will not have access to this environment if you log in to a different terminal. If we want to install a specific version of Python or a specific package at the time of creating the conda environment we can modify the previous command as follows

```
conda create --name ENV_NAME python=3.... PACAKGE_NAME=VERSION_NUMBER
```

After we finish creating an environment, we can switch from the base environment to the our environment by entering the following command.

```
conda activate ENV_NAME
```

##### Installing Packages

After creating our environment, we can view all of the packages installed in the environment using the command

```
conda list
```

If you need to install any other packages after creating your environment, ideally you would use ```conda``` to install it. For example, if we needed to install ```psycopg2```, we can search if its available through conda by running

```
conda search psycopg2
```

And if it returns a list of the different versions available, then we install it by running

```
conda install psycopg2[=VERSION]
```

Where we can specify the version we want install by adding the parameter in brackets. If for whatever reason a package is not available in ```conda```, we can always use ```pip``` to install the package. When using ```pip```, we can use the same syntax used to install packages using ```conda```. For example, to install ```psycopg2``` we can use the command

```
pip install psycopg2
```

Ideally, you should use ```conda``` to install any packages as it can better track the correct dependencies for packages installed using it. Also, we can search packages available through ```conda``` [here](https://anaconda.org/anaconda/repo) and for ```pip``` [here](https://pypi.org/project/pip-search/).

#### USING [PSYCOPG](https://www.psycopg.org/docs/)

To connect to the database in TACC, we will use the ```psycopg2``` package as it is more straightforward to create a connection compared to ```pyodbc```. Just like with other database connection packages, we need to determine the host location, port, database, username, and password. Just like in R, we can use the ```keyring``` package to safely store our password and access when trying to connect to the database. The following example shows how to use ```psycopg2``` and ```keyring``` to connect to the database. You can also use [getpass](https://docs.python.org/3/library/getpass.html) to manually input the password securely.

```Python
import psycopg2
import keyring

# Database connection information
username = 'USERNAME'
system = 'SYSTEM'
host = 'greenplum01.corral.tacc.utexas.edu'
port = 5432
database = 'uthealth'

# Set up password (only need to do it once)
keyring.set_password(system, username, 'PASSWORD') 

# Connect to database
connection = psycopg2.connect(database=database,
                            host=host,
                            user=username,
                            port=port,
                            password=keyring.get_password(system, username))

connection.autocommit = True # Commits after every transaction
```

Once connected to the database, there are multiple ways to run queries and retrieve results. Typically we can just use ```psycopg2``` to create cursor which runs the query that we pass to it. Once the cursor executes the query, it will return the results in the form of a tuple but it will not return the names of the columns. The following is a simple example on how to execute a SQL query and retrieving the results.

```Python
with connection.cursor() as cursor:
    # There can be more than one query in a string as long as they are seperated by ';' character
    query = 'select * from schema.my_table;'

    try:
        cursor.execute(query)

        # Can also use fetchone() if we want to get one row
        result = cursor.fetchall() 
    except Exception as e:
        print(e)
    finally:
        # rowcount returns number of rows affected or created, if any, otherwise returns -1
        print(cursor.rowcount)
        # Prints all columns of the first row
        print(result[0][:])

```

Another way to run queries and retrieving results can be done using ```pandas```. The following example replicates the previous example but now the results are stored into a ```pandas``` dataframe. Note that we do not need to create a cursor to use this method.

```Python
import pandas as pd

query = 'select * from schema.my_table;'

result_df = pd.read_sql(query, con=connection)
```



## Large Queries / Why is my query slow?
There is a lot of data in tables on uthealth, and not all queries should be expected to run quickly. But for an average analytic query on uthealth, you should not be waiting for an hour. Before you complain about how PostgresSQL sucks and you miss your other database, look at your query. How many tables are you trying to join? How many subqueries are you joining together? Are you casting variables to join that have billions of rows? 

### Test Queries with Smaller Tables Using Limit

If you are running a large query on two large tables, and you want to make sure the results are what you think they will be, try creating a smaller version of the table with `limit`. If I'm loading all of `truven.ccaeo` into another table joined with all of `truven.ccaet`, if I am missing a clause, for example the matching of years, I could end up with 10x as many rows as I wanted. When working in the billions, that could mean eating up all the space on the server and sitting there wondering why my query is taking so long. To make this easier, consider creating a test table with less rows. 

``` sql
create table dev.my_smaller_test_table as 
	select * from 
	truven.ccaeo 
	limit 10000
distributed by(enrolid);
```

With only 10,000 rows, the query will run faster and I won't need to wait 30 minutes to find out I made a mistake and need to modify my query and only to wait another 30 minutes and modify it.

### Is your query actually still running?

Somtimes DBeaver thinks a query is still running because it has timed out on the client side. To view which queries are actually running on Greenplum, run this query:

```sql
select usename, pid, state, waiting, query_start , query, *
from pg_catalog.pg_stat_activity 
where 
state = 'active'
order by state, usename;
```
If your query is not there, it is not actually running. If it is running, but you want to cancel it, paste in the pid of the query from the above results and run:
```sql
select  pg_terminate_backend([paste the pid here]);
```

This is also useful because your query may be running slow because someone else has a large query running. So, if things seem extra slow, you can see the other queries running, which may at least give you peace of mind. 

