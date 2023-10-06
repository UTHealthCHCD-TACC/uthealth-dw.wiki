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

Just like in R, there are several modules/packages thats allows us to connect to databases such as [pyodbc](https://github.com/mkleehammer/pyodbc) and [Psycopg](https://www.psycopg.org/docs/) with ```pyodbc``` having similar functionality to ```odbc```. Before explaining how to connect to databases, we need to first discuss how to set up the Python environment with the appropriate packages using [Anaconda](https://www.anaconda.com/).

## Anaconda

If you are not familiar with Anaconda, Anaconda is a package manager typically used for any sort of data science and data analysis task for ```Python``` and some other languages such as ```R```. Anaconda is already installed in all of the terminal servers, so the only thing we need to do is create our own environment with the packages we will be using.

### Environments

While Anaconda already comes installed with a base environment, this environment is shared with all other users which can cause dependency issues if we try modifying this environment. Anaconda does allow users to create their own Python environment by going into the command line and running the following command

```
conda create --name ENV_NAME
```

Note that if you get an error that says "conda is not recognized as an internal or external command" then that means you need to add some folders to your user's PATH environment variables -- see [this section](https://github.com/UTHealthCHCD-TACC/uthealth-dw/wiki/Connecting-from-other-programs#adding-pythonconda-to-path-environment-variables)

Once we run this command, we create an environment using the default environment configuration set up by Anaconda. This means that the environment will install the Python version that was included with Anaconda along with multiple data analysis packages such as ```numpy```, ```pandas```, and ```jupyter```. This environment is also stored locally into your user profile in the connected terminal server, meaning that no other user should have access to your environment and you will not have access to this environment if you log in to a different terminal. If we want to install a specific version of Python or a specific package at the time of creating the conda environment we can modify the previous command as follows

```
conda create --name ENV_NAME python=3.... PACAKGE_NAME=VERSION_NUMBER
```

After we finish creating an environment, we can switch from the base environment to the our environment by entering the following command.

```
conda activate ENV_NAME
```

### Installing Packages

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

## Adding python/conda to PATH environment variables
* Start button
* search for "environment"
* 'Edit environment variables for your account'
  * can't edit system environment variables w/o sysadmin permissions

highlight Path then 'Edit', 'New,' and add in these two paths on separate lines:
  ```
  C:\ProgramData\Anaconda3
  C:\ProgramData\Anaconda3\Scripts
  ```
_Note that python.exe is in `C:\ProgramData\Anaconda3` and conda.exe is in `C:\ProgramData\Anaconda3\Scripts`. If for some reason your Anaconda install isn't in the default folders then you need to go hunt down what folders those executables ended up in._

![image](https://github.com/UTHealthCHCD-TACC/uthealth-dw/assets/107161818/df841762-385f-4ae3-9906-146139520e7f)

OK your way out of both windows. Try running commands through command prompt again - it should work this time!
