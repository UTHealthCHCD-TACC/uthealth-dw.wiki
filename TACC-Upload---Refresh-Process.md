There are several steps involved in refreshing the raw data schemas in the `uthealth` database and the `data_warehouse` schema.

### TACC Raw Data

#### Truven
- Quarterly refresh
- Payment variables arrive with a half-year lag and then updated again.
- Raw data format: `*.sas7bdat.gz`
- Jeff converts to `.csv` and sent to TACC

#### Medicare
- Yearly refresh
- RX files arrive with a lag
- Raw data format: CMS CCW Extract Package `(*.exe, *.fts, *.sas, *.dat)`
- Jeff converts to `.csv` and sent to TACC

#### Optum (dod and zip)
- Quarterly refresh
- Raw data format: `*.txt.gz`
- Compressed files sent to TACC

#### Medicaid
- Yearly refresh
- Raw data format: `*.zip` (`*.txt` without header colums)
- Imported to SQL Server, exported as `.csv` and sent to TACC
- Note: Medicaid files are smaller than others and can be uploaded individually in case of an emergency using psql. Refer to documentation for how to use importing for psql.



### Sending Data to TACC

1. Lopita transfers them to a secure server on TACC.

2. If they involve a refresh of a table, as is the case with Optum, the tables marked with the `file` variable are deleted and the new tables are added. If they do not involve a full refresh, the files are appended to the raw data schema tables.

2. TACC loads using `psql` or `gpfdist`

#### Verify File Counts

You need to verify that the right number of rows have been updated.
* Optum sends an excel with row counts. There is a script to compare this sheet with the greenplum counts in [ add link here ]
* Truven's rowcounts are part of the data quality reports (Truven drive > Data Dictinoary > [Each round of data has its own folder] > Data Quality Reports)