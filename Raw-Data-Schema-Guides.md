Guides for the raw data sources enrollment tables, dx codes, key fields, etc.

# Optum
Optum provides us with claims data that are stored in the schemas ```optum_dod``` and ```optum_zip```. The two schemas have almost identical designs with the main difference occurring in the enrollment tables, with ```optum_zip``` containing a member's 5-digit zip code while ```optum_dod``` contains a member's date of death and race.

### Overview

#### Tables

|Table Name | Description |
|-----------|-------------|
|mbr_enroll | Enrollment table for Optum Zip |
|mbr_enroll_r | Enrollment table for Optum DoD |
|mbr_co_enroll | Continuous enrollment table for Optum Zip |
|mbr_co_enroll_r | Continuous enrollment table for Optum DoD |
|medical | claim detail table |
|diagnostic | diagnosis table |
|procedure | procedure table |
|confinement | admission claim table|
|rx | rx claim table|
|lab_result | lab claim table| 
|provider | provider information table |
|provider_bridge | table to link providers from the ```medical``` table with the ```provider``` table |
|lu_diagnosis | look up table for diagnostic codes |
|lu_ndc | look up table for NDC codes |
|lu_procedure | look up table for procedure codes | 

#### Member and Claim Ids

Overall, we can use the member id, ```patid```, to identify people. We can also use one of the claim ids to identify claims:
- ```clmid``` in ```medical```, ```diagnostic```, ```procedure```, and ```rx```
- ```conf_id``` in ```confinement```
- ```labclmid``` in ```lab_result```

**Note that `clmid` is not unique! They are re-used across years, so you need to join on `patid` and `clmid` when matching a claim in the `diagnostic` table with a claim in the `medical` table.**

#### mbr_enroll and mbr_co_enroll

There are two enrollment tables for each of the datasets, one that describes a member's enrollment in a healthcare plan and another that describes continuous enrollment over a certain period of time. These tables provide members' enrollment information and some other demographic information.

We can look at the ```eligeff``` and ```eligend``` columns in these tables to identify patients that were enrolled in a certain time period, usually using the ```mbr_co_enroll``` tables. This is also usually to ensure that we capture all of a patient's claims in a given time period and eliminate any bias estimate of their utilization. Let's look at the following example.

```sql
create table dev.cohort_ids
(
    select distinct patid
      from optum_zip.mbr_co_enroll
     where '01-01-2018' between eligeff and eligend
       and '12-31-2018' between eligeff and eligend
       and 2018 - yrdob >= 50
)distributed by (patid);
```

Here we create a table that will store the cohort of members that meet the requirements of being continuous enrolled sometime during the 2018 calendar year, and were at least 50 years in the given year.

#### Medical

This table contains general information of a patient's claim such as first date of service (```fst_dt```), last date of service (```lst_dt```), place of service (```pos```), revenue code (```rvnu_cd```), and bill type (```bill_type```). This table also contains a patient's ID (```patid```) and a claim ID (```clmid```) which are crucial to linking patient information or other claim information from other tables such as the ```diagnostic``` and ```procedure``` tables. Also, there are claims dating all the way back to the calendar year 2007 which can be filtered by year using the ```year``` column.

If we refer to the cohort we previously created, we can identify members that had an inpatient admission by using the columns in ```medical```. This can be done by running the following query:

```sql
select distinct m.patid,
        m.fst_dt as admit_date, 
        m.lst_dt as discharge_date
  into dev.inp_admits
  from optum_zip.medical m
  join dev.cohort_ids e 
    on e.patid = m.patid
 where substring(m.bill_type,1,2) = '11' 
   and year = 2018;
```

We can also a similar logic to identify members with ER visits using ```rvnu_cd``` and ```fst_dt``` during a certain period of time.

```sql
select distinct m.patid,
        m.fst_dt as er_date
  into dev.er_visits
  from optum_zip.medical m
  join dev.cohort_ids e 
    on e.patid = m.patid
 where rvnu_cd in ('0450','0451','0452','0456','0459') 
   and fst_dt between '01-01-2018' and '12-31-2018';
```


# Truven

Truven has a well-documented data dictionary, located on the Truven drive under T:\Data Dictionary\MScan Doc for U of Tx [year-mo]\4 - Data Dictionary

Note that payment data for Truven arrives on a lag, typically with Q4 of any given year.

# Medicare
There are two schemas for Medicare: `medicare_texas` and `medicare_national`. `medicare_national` is the standard 5% sample that many claims based research uses. `medicare_texas` is specific to the organization and is a good number of all Texas Medicare Beneficiaries. The table names and variables are the same in both schemas. Like other raw data tables, variables may be in the text format. So, if you see `::text` or `::int`, that is the PostgreSQL shorthand for casting a variable.

### Overview

#### Tables
| table name                  | description                         |
|-----------------------------|-------------------------------------|
| bcarrier_claims_k           | professional claims header          |
| bcarrier_line_k             | professional claims line level      |
| dme_claims_k                | medical equipment claims header     |
| dme_line_k                  | medical equipment claims line level |
| hha_base_claims_k           | home health claims header           |
| hha_revenue_center_k        | home health claims line level       |
| hospice_base_claims_k       | hospice claims header               |
| hospice_revenue_center_k    | hospice claims line level           |
| inpatient_base_claims_k     | inpatient claims header             |
| inpatient_revenue_center_k  | inpatient claims line level         |
| mbsf_abcd_summary           | member enrollment file              |
| outpatient_base_claims_k    | outpatient claims header            |
| outpatient_revenue_center_k | outpatient claims line level        |
| pde_file                    | part d - pharmacy claims            |
| snf_base_claims_k           | skilled nursing claims header       |
| snf_revenue_center_k        | skilled nursing claims line level   |

#### Member and Claim ID
`bene_id` is member id and will be used as the person level identifier in all tables.
`clm_id` is the claim id in all claim tables

#### Enrollment
`mbsf_abcd_summary` is the table containing member enrollment information. It's at the yearly level, so, for many variables there is the same variable repeated for each month of the year `[varname]_01, [varname]_02, ... , [varname]_12`. Often times we want people with continous enrollment during a year, so we would use `bene_hi_cvrage_tot_mons` to get those who had 12 months of enrollment during the year.

```sql
select bene_id, bene_enrollmt_ref_yr,
       state_code, bene_hi_cvrage_tot_mons
  from medicare_texas.mbsf_abcd_summary
 where bene_hi_cvrage_tot_mons::int = 12;
```

# Medicaid