Welcome to the DW wiki. **It is currently in development, so if there's a header and nothing under it, we're working on it!** This may mean using the data_warehouse schema in the uthealth database, but a lot of it applies to anything in the uthealth database, such as the optum_zip schema and so on. This is a place to store knowledge for the programming team, using the data warehouse, and other things related to the team. Why use a Wiki? Because multiple people can edit it, it's what programmers are supposed to do, you are a programmer, and whatever job you apply for someday will want you to learn about proper documentation. Why use github? BECAUSE EVERYTHING ACTUALLY IS ONE PLACE. And you can't screw up someone's elses file without their permission! And if you do screw up their file, you can recover changes. 

# Using GitHUB
Github != Git, but using Github Desktop is our current practice. [Download it here](https://desktop.github.com/). The [documentation](https://docs.github.com/en/desktop) or [Youtube](https://www.youtube.com/results?search_query=github+desktop) can explain it better than me, and because you love to read documentation because you want to be good at your job, it would be best to learn from them, in the meantime, we will put some explanations on getting set up here. Github isn't just for working collaboratively, you can also use it for smaller projects to help keep track of your own changes. In general there are storage limits, so it isn't the place to keep large .csv files. Just your code. Try making repositories for yourself! That may help get you familiar with the operations before you jump into a shared environment.

## Downloading Github Desktop. 
[Download here](https://desktop.github.com/)

### Branches 

**You do not want to make edits while using the Master branch. Always make sure you've switched to another branch before making changes.**

### Commits 

### Pull requests

# Connecting to Greenplum using DBeaver

First and foremost, these instructions assume you have already set up and activated your account with TACC. If not, contact your supervisor or an admin and we'll get that process started (usually ~24 hr turnaround).

Open up DBeaver and select from the top menu Database -> New Database Connection. Change the database type to `All` and select Greenplum. Click on `Next`.

![image](https://user-images.githubusercontent.com/107161818/219792626-01624601-b691-4157-af0b-524a5bec208a.png)

Enter in the following information:
* Host: greenplum01.corral.tacc.utexas.edu
* Port: 5432
* Database: uthealth
* Username / Password: These are your TACC credentials, not UTH credentials

then click on `Edit Driver Settings`

![image](https://user-images.githubusercontent.com/107161818/219792855-1510837c-cac0-440a-960e-a3055302cbdc.png)

Click `Add File`, then `Libraries`, and navigate to `C:\DBDrivers` (make sure you are doing this from terminal 4, 5, or 6). Change the file type filter to all, and then add the 3 *.jar files that start with 'post'. Remove any additional drivers, and then click `OK`.

![image](https://user-images.githubusercontent.com/107161818/219793189-1a952a9d-5bb4-4457-9ed3-4fc6abe93c1a.png)

At this point, you can click `Test Connection`, and if successful, click `Finish`.


### Basic Use 
#### Executing Queries

You do not need to highlight your query and click on the arrow on the left bar. Your life will be made much easier if you use a few basic shortcuts. Use (in Windows) `ctrl+enter` to execute the query your current cursor is at. Use `alt+x` to execute the script in the editor window. If you hover over any button, it will show you the shortcut. If you will be programming and writing scripts, you really need to learn to use shortcuts. In general, learning to jump through text without using your mouse can be very helpful. Try to do it for a week and you'll be surprised how much easier your life becomes. Read more about DBeaver shortcuts [here](https://dbeaver.com/docs/wiki/Shortcuts/). Many different programs will have different shortcuts, such as VSCode, but learn them. Please do learn them. 

#### Set up Project Folders

You can set up project folders with connections and links to your folders so that when you return to DBeaver, you don't have to navigate to each folder from explorer each time you want to use them. 
**DBeaver will start with a "General" project, but you can create a new one if you like:**



<img src="https://user-images.githubusercontent.com/64114008/202489775-ea7bec5b-8720-4650-b172-3cac8dbd2b94.png" width="400">


**Right click on script, go Create -> Link Folder**


<img src="https://user-images.githubusercontent.com/64114008/202490139-e77a3da9-aaaa-44f9-932c-f22f9b9c92f7.png" width="400">




And you can select the folder you want to be kept in your scripts folder every time you open DBeaver. Less clicking around is better!


### Problems

DBeaver (or a Windows firewall, we still need to figure out which) may believe a connection to be idle and reconnect to the database automatically. In this case, if you had a long running query that DBeaver is running, it may try to start the query again. If you get a connection lost message and you see a query still running, double check the activity log see if they are running. Refer to the part of the wiki on checking if a [process is running](https://github.com/UTHealthCHCD-TACC/uthealth-dw/wiki/Data-Warehouse-and-Greenplum-Guide#is-your-query-actually-still-running). Kill your process according to the steps described in that part of the documentation. If your long running query is still running and you see the same query there that started more recently, kill the one that started more recently, and your original query will keep running. 

## New Members

#### Granting Roles When Someone New Joins

When someone new starts, they need to be assigned a role, which makes managing access a lot easier, versus granting individual access. For those not editing the `data_warehouse` schema or the raw data schemas, we use `uthealth_analyst`. So, for a new person, when they start, you (whoever is uthealth_dev or superuser) would want to:

``` sql
grant uthealth_analyst to newpersonusername;
```
