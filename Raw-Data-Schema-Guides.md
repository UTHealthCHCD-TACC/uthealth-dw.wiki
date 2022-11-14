Guides for the raw data sources enrollment tables, dx codes, key fields, etc.

# Optum

# Truven

# Medicare
There are two schemas for Medicare: `medicare_texas` and `medicare_national`. `medicare_national` is the standard 5% sample that many claims based research uses. `medicare_texas` is specific to the organization and is a good number of all Texas Medicare Beneficiaries. The table names and variables are the same in both schemas. Like other raw data tables, variables may be in the text format. So, if you see `::text` or `::int`, that is the PostgreSQL shorthand for casting a variable.

### Overiview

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