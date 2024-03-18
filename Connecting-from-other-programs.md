Stat programs are great for doing statistics, not processing giant amounts of data. But, the benefit of connecting to the database from a Stats program is that you can use the connection to run data intensive operations IN THE DATABASE, and store your smaller query results in an object in the stats program. For example, instead of running a query in DBeaver, waiting for it to export to CSV, and then importing your .csv to R every time you want to re-run your analysis, and then doing that again if the query changes, you can just run the SQL file or command from a stats program and pull the results right into your data frame or whatever it is you are using. Make your life easier!

# SAS

To connect to Greenplum from SAS, first create an ODBC connection from Windows search for program -> ODBC Data Sources. Then click on `Add...` and scroll down to `SAS ACCESS to Greenplum`.

![image](https://user-images.githubusercontent.com/107161818/219784518-a1dfc15c-6437-467e-b2da-abd78e6c995e.png)

Enter the Host Name: `greenplum01.corral.tacc.utexas.edu` and Database Name `uthealth`. If you change the name of the data source, just remember to change it in the SAS code as well.

![image](https://user-images.githubusercontent.com/107161818/219784570-f360760d-3a39-4fb1-bf2e-a31b545d36bb.png)

Under security tab, change Encryption Method to `1-SSL` and uncheck `Validate Server Certificate.` You can Test Connection at this time, or just hit `OK`.

![image](https://user-images.githubusercontent.com/107161818/219784609-7ce45969-956b-4d23-8c17-a67f5575c1c5.png)

Then, from SAS, use the following code:

```
libname src greenplm dsn=GreenplumSAS user=tacc_username password=tacc_password schema=table_name;
```
Be sure to replace the `tacc_username` and `tacc_password` with your actual TACC credentials.

# R

These instructions presuppose that you have an account set up with [TACC](https://portal.tacc.utexas.edu/) and have access to the SPH servers (4, 5, and 6). This code MUST be run from an R session on one of the servers, or else connection will not succeed.

The required packages for connecting to data_warehouse in R are [RPostgres](https://cran.r-project.org/web/packages/RPostgres/index.html) (for creating the connection) and [DBI](https://dbi.r-dbi.org/) (for server communication functions), but an important consideration is password management. You should NEVER hard-code your password into any document, including code! Note that the code below uses [pacman](https://cran.r-project.org/web/packages/pacman/index.html) for easy package management.

Here are two options for password management:

## USING [RSTUDIOAPI](https://cran.rstudio.com/web/packages/rstudioapi/index.html) (asks for password every time but requires no setup)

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

## USING [KEYRING](https://cran.r-project.org/web/packages/keyring/index.html) (saves password to OS)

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

### Useful DBI functions: (full documentation [here](https://dbi.r-dbi.org/reference/))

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

## Notes
The most frequent error encountered is primarily due to TACC autodisconnecting after a certain amount of inactivity. Just connect again.

You CAN connect to TACC through `odbc`, although it is not recommended, as writing tables is extremely slow through an `odbc` connection.

# Python

There are a million ways to set your environment up for coding in Python, but here's one that works:

## Set up your conda environment
  * Make a copy of [this](https://github.com/UTHealthCHCD-TACC/uthealth-dw/blob/master/greenplum/python_scripts/uth_helpers/xz_env.yml) .yml file and make sure you know where you put it
      * This .yml file initializes your conda environment with the packages it needs so you don't have to install each one individually
      * You can't use it yet though - you need to first change two instances of `xz_env` to an environment name of your choosing
        * at the top where it says `name: xz_env` --> `name: your_env_name`
        * at the bottom where it says `prefix: C:\Users\xzhang3\.conda\envs\xz_env` --> `prefix: C:\Users\xzhang3\.conda\envs\your_env_name`
      * Save the file
      * Change the name of the .yml file to match your environment name
  * From start menu, search for `Anaconda Prompt` and open it

    * ![image](https://github.com/UTHealthCHCD-TACC/uthealth-dw/assets/107161818/4695ce49-1c85-442a-b485-44d0182f21d8)
    * Run the command:
    ```
    conda env create --file C:\your\file\location\xz_env.yml
    ```
    (Make sure you change the file location to the .yml file you just edited)
  * Wait patiently while your packages get installed
  * Sometime in the middle it'll ask for admin access for python.exe - just hit 'NO' (you'll need to hit enter to continue after this)
  * Once everything's done installing, you'll be asked to activate your newly created environment
  * Run command `conda activate your_env_name`
  * You'll know it worked if you see something that looks like this:

![image](https://github.com/UTHealthCHCD-TACC/uthealth-dw/assets/107161818/1d10c23b-ee79-41c3-bd12-c69c35160b6e)

### Installing Packages

After creating our environment, we can view all of the packages installed in the environment using the command

```
conda list
```

If you need to install any other packages after creating your environment, use `conda` to install it. For example, if psychopg2 isn't installed,  search for it by by running

```
conda search psycopg2
```

If it returns a list of different versions, install using:

```
conda install psycopg2[=VERSION]
```

Where we can specify the version we want install by adding the parameter in brackets. If for whatever reason a package is not available in ```conda```, we can always use ```pip``` to install the package. When using ```pip```, we can use the same syntax used to install packages using ```conda```. For example, to install ```psycopg2``` we can use the command

```
pip install psycopg2
```

Ideally, you should use ```conda``` to install any packages as it can better track dependencies.

### Resources:
* [Anaconda](https://www.anaconda.com/)
* [Search for Anaconda packages](https://anaconda.org/anaconda/repo)
* [Search for PIP packages](https://pypi.org/project/pip-search/)
* [Docs for pyodbc](https://github.com/mkleehammer/pyodbc)
* [Docs for Psycopg](https://www.psycopg.org/docs/)


## USING [PSYCOPG](https://www.psycopg.org/docs/)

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

# You can also write the connection settings like this
connection = psycopg2.connect(f'''database={database} host={host} user={username} port={port} password={keyring.get_password(system, username)}''')

connection.autocommit = True # Commits after every transaction
```

There are also additional parameters you can add to the connect function to configure the connection to the database server. You can view these parameters [here](https://www.postgresql.org/docs/9.4/libpq-connect.html) in section **31.1.2 Parameter Key Words**. These parameters can be useful when you want to create a stable connection when running scripts with long running queries. For example, the following line shows how to add the ```keepalives``` and other parameters to allow the script to check if the connection is active while it is running.

```Python
connection = psycopg2.connect(f'''database={database} host={host} user={username} port={port} password={keyring.get_password(system, username)} keepalives=1 keepalives_idle=30 keepalives_interval=10''')
```
## Alternate way to connect to GP
Sometimes you don't want a giant block of code defining your connection at the top of every script.

[link](https://github.com/UTHealthCHCD-TACC/uthealth-dw/tree/master/greenplum/python_scripts/uth_helpers)

## Running Queries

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
# psql

Unfortunately, the interplay between our servers and DBeaver makes an environment where any query that takes > 1/2 hour ends up timing out (yes we have tried to fix this using DBeaver settings - no, nothing that anyone's tried so far has worked. You're welcome to try). To make matters worse, DBeaver will automatically _restart_ queries that it thinks has timed out, making long queries take an infinitely long time.

To get around this, we can use **psql**!

psql works through the command line. To get started, open cmd

Method 1: Search windows -> "cmd" -> hit enter<br>
Method 2: Windows key + R (Run) -> "cmd" -> hit enter

From there, you can connect to UTHEALTH on Greenplum

```sql
--connect to uthealth db via psql
psql -h greenplum01.corral.tacc.utexas.edu -d uthealth -U username -W

```
Replace 'username' with your username. After hitting enter, you'll be prompted for your password. Once a connection is made successfully, you can type in sql queries normally. Congratulations!

...but generally this isn't very useful. Instead, you'll probably want to run a SQL script:

```sql

--declare directory for scripts
/cd C:\your\sql

--show what current directory is
/!

--execute a script stored locally (only works after establishing connection)
/i C:\your\sql\file.sql

--connect and run a script as a single line (most useful)
psql -h greenplum01.corral.tacc.utexas.edu -d uthealth -U username -W -f "C:\your\sql\file.sql"

```
Much better! But the next problem is, how do we know that our queries are going through? How long is everything taking? This is where you'll want to add timestamps into your sql code:

```sql
--timestamp a thing
select 'Script started at: ' || current_timestamp as message;

[your sql code goes here]

select 'Task 1 completed; moving on to task 2 at: ' || current_timestamp as message;

[more sql code goes here]

select 'Vacuum analyze started at: ' || current_timestamp as message;
vacuum analyze my_schema.my_table;

select 'Script completed at at: ' || current_timestamp as message;
```
Xiaorui has tried multiple methods of timestamping; this is the best (and only) method that's compatible with our version of postgresql/Greenplum.

You'll know things are working if you see something that looks like this:
![image](https://github.com/UTHealthCHCD-TACC/uthealth-dw/assets/107161818/4623508a-54fd-4dcb-b495-d5abd705c14e)

Another way to monitor the progress of your sql script is to use pg_catalog to look for active queries

```sql
--See active queries
select usename, pid, state, waiting, query_start , query, *
from pg_catalog.pg_stat_activity where
usename in ('your_username') and ---- put your username
state = 'active'
order by state, usename;

```

Last point to note is that even using psql, you'll still run into time-out issues. That's because it's our servers that's causing the time-out, not the connection. The good part is that you can more or less trust psql to run your code faithfully. The bad part is that any script containing long queries will require some babysitting - you'll have to manually restart the next code block after the long query is done running. Because of this, it's useful to keep a temp.sql file around that you can just copy/paste the next code block into.

Good luck!




