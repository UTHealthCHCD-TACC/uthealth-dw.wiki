# Feature Requests

**Statuses:**
* Pending: This feature has not yet been added to the list of improvements for the next version
* Approved: This feature HAS been added to the list of improvements for the next version
* Added: This feature has been incorporated (date or version should be noted in comment)
* Tabled: After consideration, this feature will not be incorporated (reason should be noted in comment)

| Date Requested | Feature   | Status | Comment |
| -------- | ------------- | ------- | ------- |
| 11/20/24 | Add ndc, quantity, and unit to claim_detail | Added | 12/05/24
| 06/23/23 | Add table_id_src to claim_diag | Added
| 06/23/23 | Smush 3 bill type columns into 1 column | Added
| 09/20/23 | Add claim_status to pharmacy_claims for Medicaid | Added
| 2/16/23  | Add claim_status to claim_detail and claim_header | Added | 11/29/23 |
| 01/24/24 | Change mapping of allowed amount for Medicaid RX | Added | 01/25/24
| 4/8/24  | Remove non-alphanumeric characters from diag_cd in claim_diag | Implemented | Implemented 4/11/24; Formal code change pending |
| 2/16/23  | Add inpatient/outpatient indicator to claims tables  |  Tabled | Definition of inpatient varies |
| 2/22/23  | Add county in enrollment tables | Tabled | Zip and county do not map 1-1   |
| 2/22/23  | Add age_group in enrollment tables | Tabled | No standard grouping across projects  |

# Changelog

## 12/13/24
Truven raw data has been updated for 2022 (pay column populated) and 2023 (pay column not populated).

Additionally, updated Truven data has been loaded into the Data Warehouse.

## 12/05/24
Medicare National and Medicare Texas raw data have been updated for 2022/2023 (pde files updated for 2021/2022)

Additionally, Medicare National and Medicare Texas data for 2022 and 2023 have been loaded into Data Warehouse

3 new columns have been added to the claim_detail table: `ndc`, `ndc_qty`, and `ndc_unit`. Rationale: there are ndc codes in the claims files that were previously left out of the data warehouse entirely. These columns are only populated for Medicare Texas/National - all other data sources are null.

Note that ndc/ndc_unit even within Medicare are both sparely populated (~4-5%). ncd_qty is fully populated, but is predominantly 0 for the rows where ndc is null.

| Source table | Source column | Target column |
|--------------|---------------|---------------|
| Inpatient / HHA / Hospice / SNF / Outpatient | ndc <br> ndc_qty <br> ndc_unit | rev_cntr_ide_ndc_upc_num <br> rev_cntr_ndc_qty <br> rev_cntr_ndc_qty_qlfr_cd |
| Bcarrier | --none-- | Note: line_ndc_cd is a placeholder column (all null) |
| DME | line_ndc_cd | ndc <br> Note: ndc qty/units do not exist in this table |

## 05/29/24 New billing_provider_type column added + provider_specialty column is now populated for Medicaid
**Relevance: Medicaid**

A new column, `billing_provider_type` has been added to the claim_header table. Currently, this column is only
populated for Medicaid. `billing_provider_type` is populated with `bill_prov_ty_cd` and `bill_prov_typ_cd` from the Medicaid `clm_header` and `enc_header` tables, respectively. 

Additionally, the `provider_specialty` column is now populated for Medicaid. `provider_specialty` is populated with `bill_prov_sp_cd` and `bill_prov_spc_cd` from the Medicaid `clm_header` and `enc_header` tables, respectively.


## 04/11/24 Diagnosis Code clean-up in data_warehouse.claim_diag
**Relevance: Medicaid, Medicare**

Some diagnosis codes in the claim_diag table have retained punctuation. Rates of retained punctuation are as follows:

| Data Source | Rowcount   | Non-alphanumeric Rows | Percent |
| -------- | ------------- | ------- | ------- |
| mdcd | 2459589127 | 2467458 | 0.10032%
| mhtw | 18985102 | 2039 | 0.01074%
| mcpp | 28492398 | 21206 | 0.07443%
| mcrn | 1396571843 | 12 | 0.00000086%
| mcrt | 1954810940 | 2 | 0.00000010%
| trum | 1645904212 | 0 | 0%
| truc | 1645904212 | 0 | 0%

Affected rows have now been fixed using<br>
`regexp_replace(diag_cd, '[^a-zA-Z0-9]', '', 'g')`

A full fix will be implemented at the next data refresh for each data source.

## 03/14/24 Provider_type split into provider_taxonomy and provider_specialty + bug fix
**Relevance: All Data Sources**

On both claim_header and claim_detail tables, the column `provider_type` has been split into `provider_taxonomy` and `provider_specialty`

`provider_taxonomy` : contains [NUCC taxonomy codes](https://taxonomy.nucc.org/) exclusively <br>
`provider_specialty` : contains either text descriptions or provider specialty codes that are specific to the data source

Here's the breakdown of how provider specialties are designated for each data source in data warehouse as well as the rate at which they are populated:

| data_source | format | claim_header population % | claim_detail population % | reference_table |
| --- | --- | --- | --- | --- |
| mdcd | NUCC taxonomy codes | 99.7% | 36.4% | reference_tables.<br>medicare_provider_specialty_code_crosswalk  |
| mcpp | NUCC taxonomy codes | 100% | 34.0% | reference_tables.<br>medicare_provider_specialty_code_crosswalk  |
| mhtw | NUCC taxonomy codes | 99.6% | 27.6% | reference_tables.<br>medicare_provider_specialty_code_crosswalk  |
| mcrn | Medicare provider specialty codes (2-3 digits alphanumeric) | [NULL] | 51.4% | reference_tables.<br>medicare_provider_specialty_code_crosswalk |
| mcrt | Medicare provider specialty codes (2-3 digits alphanumeric) | [NULL] | 50.0% | reference_tables.<br>medicare_provider_specialty_code_crosswalk  |
| truc | Truven provider specialty codes (1-3 digits numeric) | 11.1% | 96.8% | reference_tables.<br>truven_prov_specialty_cds |
| trum | Truven provider specialty codes (1-3 digits numeric) | 13.6% | 97.0% | reference_tables.<br>truven_prov_specialty_cds |
| iqva | Abbreviated description | ? | ? | [pending] |

In the course of implementing this change, a bug that affected both the Truven partitions of claim_header was discovered. Previously, the numeric provider_type had a trailing `.0` (example: `380` (Oncology) would be formatted as `380.0`). This has now been corrected.

## 02/16/24 Medicare Provider Specialty Codes - NUCC Taxonomy Crosswalks Added

Two new reference tables were added to the `reference_tables` schema:

```
reference_tables.medicare_provider_specialty_code_crosswalk
reference_tables.medicare_provider_specialty_code_crosswalk_1t1
```

The first table is a cleaned up import of Medicare's crosswalk with annotations removed

Source: https://data.cms.gov/provider-characteristics/medicare-provider-supplier-enrollment/medicare-provider-and-supplier-taxonomy-crosswalk

The second table (ending in _1t1) is a one-to-one table that maps the provider specialty code to the most general NUCC taxonomy code. The most general code is defined as the first taxonomy code mapped to a given Medicare provider specialty code on the Medicare crosswalk - Medicare orders their crosswalk such that the general code is listed first, followed by more specific codes.

Medicare updates their table semi-annually. For our purposes, annual updates should be sufficient.

## 02/01/24 DW Claim Detail - Medicaid - Bug fix

There was an issue causing the bill and drg_code columns on the claim_detail table to be null for Medicaid encounters (CLM and HTW tables were not affected). This issue was due to a lack of compatibility between the Medicaid loading code and the 6/28/23 change combining the 3 bill type columns into 1 single column; the change would have affected live Data Warehouse tables as of the 09/20/23 update, when Medicaid was refreshed.

This issue has been fixed - bill and DRG columns are now populating correctly.

## 01/25/24 DW Pharmacy - Medicaid mapping altered slightly

Change:

| Column Name | Previous Mapping | New mapping |
|-------------|------------------|-------------|
| total_charge_amount | gross_amt_due | NULL |
| total_allowed_amount | NULL | gross_amt_due |

Rationale: This resolves a disparity in RX costs between 5 Agency and Health of Texas projects (see e-mails Jan 24th 2024, referencing leadership e-mail 11-13-19)

## 12/19/2023 Medicare data loaded into Data Warehouse
**Relevance: Medicare**

Medicare data for 2020 and 2021 have been loaded into Data Warehouse

## 12/15/2023 Medicare raw data refreshed for 2021
**Relevance: Medicare**

Medicare raw data has been refreshed for 2021 (both Medicare Texas and Medicare National Sample), and rowcounts have been verified.

Additionally, 4 new tables were added:
* mbsf_cc_summary | [Resdac documentation](https://resdac.org/cms-data/files/mbsf-27-cc)
* mbsf_chronic_summary | [Resdac documentation](https://resdac.org/cms-data/files/mbsf-30-cc)
* mbsf_oth_cc_summary | [Resdac documentation](https://resdac.org/cms-data/files/mbsf-other-conditions)
* mbsf_costuse | [Resdac documentation](https://resdac.org/cms-data/files/mbsf-cost-and-use)

Summary of the 3 chronic condition tables:

|  | mbsf_cc_summary   | mbsf_chronic_summary | mbsf_oth_cc_summary |
| -------- | ------------- | ------- | ------- |
| Number of conditions | 27 | 30 | 35
| Example of conditions | Anemia<br> Cancer (various)<br> Heart Failure<br> Stroke | 27 conditions in cc +<br> Urological Cancers<br> Parkinson's<br> Pneumonia | ADHD<br> Drug use<br> Migraine<br> Schizophrenia
| Format | First occurrence date<br> Mid year indicator<br> End of year indicator | First occurrence date<br> End of year indicator | First occurrence date<br>End of year indicator

More information: https://www2.ccwdata.org/web/guest/condition-categories-chronic

## 11/29/2023 Claim_type modified; Claim_status, Line_status added

**Relevance: All data sources, but only Medicaid currently has populated data**

* Claim_header:
  * Claim_type - previously only had 'P' (Professional) and 'F' (Facility) designations
    * Now includes 'D' for Medicaid dental claims (see column mapping for details)
  * Added Claim_status **(new column)**
    * Can use this column to identify claims based on paid/denied/etc. status
    * clm tables: clm_cur_stat_cd
    * enc tables: enc_stat_cd
* Claim_detail:
  * Added line_status **(new column)**
    * same as claim_status but on line-level
    * clm tables: dtl_stat_cd
    * enc tables: enc_stat_cd

Column mapping has been updated to reflect these changes

## 10/18/2023 DW Truven Q4 2022 data loaded
**Relevance: Truven**

Truven 2022 Q1-Q4 data has been loaded into data warehouse.

One substantive change:
* diag_position in claim_diag table has been changed from an integer to varchar(2)
   * This is in preparation for adding IQVIA into the data warehouse
   * Coding:
      * `P` = Primary/principal diagnosis
      * `A` = Admitting diagnosis (Truven does not have admitting dx)
      * `D` = Discharge diagnosis (Truven does not have discharge dx)
      * Otherwise numbered as positions previously were
   * Please note that 's' tables have a primary diagnosis column whereas 'o' tables do not

## 10/09/2023 DW Medicare Claims tables refreshed
**Relevance: Medicare**

* Claims tables:
  * Charged/allowed/paid columns have been changed to better reflect the true values of these columns (see column mapping on CDEXTRA for details)
  * referring provider, billing provider, attending provider, and operating provider have been filled in (previously were null in many cases)
  * Introduced new columns `copay`, `coinsurance`, `deductible`, and `oop` to claim_header (to reflect the fact that a substantial portion of the Medicare data ONLY provides payment information on the claim-level, not the line-level)
  * The service date, year, and fiscal year now are derived from the `clm_from_dt` column (previously were derived from the `clm_thru_dt` column)
  * Dates for procedure codes now use the `prcdr_dt*` column instead of the `clm_from_dt` column (this will more precisely indicate when a procedure was performed)
  * `claim_id_src` and `member_id_src` have been loaded into to all tables for easier troubleshooting
* Pharmacy table:
  * Bug in code to generate uth_rx_claim_id was fixed; Medicare Texas pharmacy claims table was previously missing claims due to bug
  * Payment column calculations also minorly changed - see column map for details
  * `oop` column added; `ptnt_pay_amt` has been mapped to `oop`
  * Quantity was previously an integer - it has now been converted into numeric(13,3) format to accommodate Medicare's quantity column (which can have decimal values)
* An edited, condensed version of the Medicare provider specialty table is now available in reference_tables.medicare_provider_specialty_codes. Original table available [[here](https://resdac.org/sites/datadocumentation.resdac.org/files/Claim%20or%20Revenue%20Center%20Rendering%20Physician%20Specialty%20Code%20Table%20FFS.txt)] Note that the provider specialty codes for bcarrier tables are a subset of this table.
* Note also that NO ADDITIONAL NEW RAW DATA has been added - Medicare data continues to still be recent up until 2020 (2019 for pde_file) - the focus of this update was to correct errors in the original loading scripts.

## 10/05/2023 Truven raw data refreshed for 2022 Q1-Q4
**Relevance: Truven**

Truven raw data has been refreshed for 2022 Q1-Q4, and rowcounts have been verified.

## 09/20/2023
**Relevance: Medicaid**

Medicaid data in data_warehouse has been updated for FY 2022.

Substantive changes:
* Previously, the dim_uth tables only had `mdcd` as data source even if the claim or member should have been listed as 'mhtw' or 'mcpp'. This has now been fixed.
  * In order to fix this, Medicaid members who have been in more than one demographic now have TWO distinct `uth_member_ids`
  * This fixes the issue of missing `uth_member_ids` when joining on `data_source`
  * If doing analysis on Medicaid and you DON'T want to exclude HTW or CHIP Perinatal, you'll have to use the `member_id_src` column.
* `claim_status` has been added to pharmacy_claims (only Medicaid has this column populated, currently). You can now distinguish between paid pharmacy claims and revoked/denied claims.
* As a reminder, the monthly enrollment tables contain imputed enrollment data for records that do not match enrollment tables.
  * You can distinguish these claim-created records using the `claim_created_flag` column (TRUE means records are not from the enrollment table.)
  * About 25% of records are for people who are in enrollment table, but are not listed for that year-month (The remaining 75% are for people who do not appear on enrollment tables at all)
  * These records represent < 1% of all rows

## 08/03/2023 Truven DW updated for Q3 2022
**Relevance: Truven**

Truven data in data_warehouse is current up to Q3 2022

Substantive changes:
* Data source truven `truv` has now been split up into `truc` (Truven Commercial) and `trum` (Truven Medicare Advantage).
  * This should somewhat decrease query times as you no longer have to search through dx codes or proc codes for all of Truven, only the portion that is relevant.
* column `table_id_src` has been added to `claim_diag` and `claim_icd_proc`
* The algorithm for removing duplicate ICD proc codes from claim_icd_proc has been altered very slightly
  * Priority is higher position number > proc code from `S` table preferred over `F` table
  * Should not realistically affect results, I just had to implement some kind of rule to support adding `table_id_src` to the table

## 08/01/2023 Medicaid raw data updated for FY22
**Relevance: Medicaid**
* Medicaid raw data has been updated for FY2022 and rowcounts have been verified

## 07/26/2023 2 minor changes to data
**Relevance: Medicare, Medicaid**

* Medicare raw data `mbsf_summary` previously had outdated data loaded for 2019
  * Outdated data has been removed and replaced with the correct data
  * [[ticket](https://github.com/UTHealthCHCD-TACC/uthealth-dw/issues/48)]

* Medicaid raw data table `chip_uth` has been deleted.
  * Replacement table `chip_enrl` introduced in April 2023
    * same as `chip_uth` except it has risk_group_cd and chip_per_fl, which lets you identify CHIP Perinatal enrollees

## 07/11/2023 Truven raw data refreshed for 2022 Q1-Q3
**Relevance: Truven**

Truven raw data has been refreshed for 2022 Q1-Q3, and rowcounts have been verified.

## 06/28/2023 Bill type now changed into a single column

**Relevance: All**

Previously, the claim_details table had 3 columns for bill type:
  - bill_type_inst
  - bill_type_class
  - bill_type_freq

These columns have now been smushed together to create the column `bill` which is varchar(4) but in practice 3-digit numeric. `bill_type_inst`, `bill_type_class`, and `bill_type_freq` are now considered deprecated and will be removed at a later date to give users time to modify their code.

## 06/27/2023 DW Medicare enrollment table refreshed

**Relevance: Medicare**

Substantive changes:
  * Enrollment Tables:
    * Fixed bug where enrollees with null in ptd_contract_id were excluded from table
    * Fixed bug where enrollees in Medicare_Texas were excluded from Medicare_National enrollment table
    * Columns age_months, age_cy, age_fy, table_id_src, member_id_src, load_date, and consecutive_enrolled_months have now been populated
    * Calculation of age_cy tweaked slightly - previously was a simple difference between year(dob) and year, but current code calculates the age at end of calendar year and fiscal year for age_cy and age_fy, respectively
    * Medicare part C enrollees now identified in column plan_type as per [RESDAC documentation](https://resdac.org/cms-data/variables/part-c-contract-number-january).
    * DUAL is now a character variable rather than an int to accommodate the three designations for Medicare dual enrollment (specific to Medicare-Medicaid duals ONLY): 0 (Non-dual), 1 (Full dual), and P (Partial dual). See [RESDAC documentation](https://resdac.org/cms-data/variables/monthly-medicare-medicaid-dual-eligibility-code-january) for details.
  * Other misc backend code improvements for sustainability and increased efficiency

Please note that some cost-related columns in Medicare claims tables are mismapped - we are awaiting a reply from RESDAC to confirm correct mapping. For the time being, please use raw data for costs.

## 05/10/2023 Truven Q2 2022 data loaded into Data Warehouse

**Relevance: Truven**

Substantive Changes:
* Truven data is recent up to Q2 2022
* References to msclmid (which is not unique) have been changed to claim_id_derv, which is unique and is the concatenation of msclmid || enrolid || facprof.
* Enrollment tables: Now include MSA column
* Monthly enrollment: Age_derived has been changed to age_cy (variable renamed)
* Yearly enrollment: Nulls are no longer considered when aggregating data for a year
* Claims tables: Pay-related columns were incorrectly mapped - Fixed.
* Claim_detail: fixed the way that stdprov converts to text (removed decimal)
* Pharmacy_claims: Issue with rx_claim_ids mapping to > 1 uth_rx_claim_id fixed
* Additional backend streamlining which doesn't bear mentioning

Column maps have also been updated on CDEXTRA/Data-Management/Documentation/Data Dictionaries/Column Maps - Data Warehouse

## 04/25/2023: Updated derived cost for Optum_zip and Optum_dod

**Relevance: Optum**

Optum raw tables have been updated for both the optum_zip and optum_dod schemas.

Medical table: added column service_type, which is derived from TOS_CD and corresponds to column tos1 on SPC server. Used in calculating derived cost, and can take one of four values:
- ANC - ancillary
- FAC_IP - facility inpatient
- FAC_OP - facility outpatient
- PROF - professional


Medical, Confinement, and RX tables - added following columns:
- derv_cost: derived cost, equal to standard cost (std_cost) * cost_factor from ref_optum_cost_factor (depends on year and service type)
- derv_cost_yr: updated to 2021, the year that the most recent cost factor table is based on

## 04/07/2023: Imputed data added to DW Medicaid monthly enrollment

**Relevance: MEDICAID ONLY**

Member Enrollment Monthly has been updated to include rows for members who have claims generated in months where they do not have enrollment records based on these rules:

- Members who have a matching record for the fiscal year but not the month claim was generated in will have their demographic information pulled from that year
  - e.g. Member is enrolled March - August for 2020, but has a claim generated in January. A new row on the monthly enrollment table is created using data from fiscal_yearly table for 2020 with month_year_id = 202001
- Members who DO NOT  have a matching record for that year or have never appeared on any enrollment table have member demographics pulled from
  - clm_proc/enc_proc tables (sex and dob - age is calculated)
- Plan type
  - Plan type is always pulled from clm_header/enc_header (not fiscal_yearly table, even if data exists)
    - clm_header - clm_program_cd = 100 -> FFS
    - enc_header - prog
  - SMIB and HTW are left NULL
  - consequently, all imputed records are of data source `mdcd`
- Created rows on the monthly enrollment table are identifed as
  - claim_created_flag (boolean) = `true`
  - table_id_src =
    - `imputed` if pulled from yearly table
    - `clm_proc` or `enc_proc` if pulled from one of those tables

**For analyses requiring member enrollment, include:**

```sql
where claim_created_flag is NULL
```


## 04/03/2023: DW-Medicaid tables modified for Chip Perinatal

**Relevance: MEDICAID ONLY**

Due to CHIP Perinatal being introduced, the following changes have been implemented on the monthly/yearly enrollment tables in the data_warehouse.

### Both tables:
**CHIP Perinatal has been incorporated** – we have received a table from Medicaid that indicates risk group (monthly level), so if risk group is between 309 and 311 and the member is on the CHIP enrollment table, then that member is enrolled in CHIP Perinatal for that month-year.
- CHIP Perinatal is for unborn children, so generally speaking it is a short-term enrollment
- Very restricted coverage – only covers prenatal care
- HOWEVER, due to extensions some members have continuous enrollment > 9 months

**CHIP Perinatal and Healthy Texas Women have been split off into their own partitions** – this means that if a member was enrolled in one of those programs in a given month/year, their data sources have been changed to:
	mccp – CHIP Perinatal (Medicaid ChiP Perinatal)
	mhtw – Medicaid Healthy Texas Women

Note that data_source was set up so that it had to have exactly 4 characters (and cannot be changed without completely rewriting the entire data_warehouse), hence the awkward names.

There are plans to change the data type for data_source so we aren’t as restricted, but that will be time-consuming and will have to be done as time allows.

**Plan code ‘KW’ + others incorporated.** As Jeff/Xiaorui discovered, plan code ‘KW’ was not mapping because our lookup table was from 2018. Rachel N helped us get an updated version – that has been incorporated, and so plan types that previously were mapped as NULL have now been mapped to

### Monthly Table:
**Major change 1:** Occasionally, the raw data will indicate that a member is enrolled in > 1 program for a given month-year. Previously, the heirarchy was:

CHIP > STAR+PLUS = STAR Kids > STAR Health > STAR > Null
…And other plans were not considered.

Currently, the heirarchy has been changed to:
	CHIP Perinatal
	HTW
	CHIP
	STAR% [all STAR programs are treated as equivalent]
	Everything else (FFS/MCCP/PCCM) [next update change to (FFS>MCCP/PCCM)]

The number of rows deleted through this heirarchy is appx 700K out of 590 milllion, or about 0.1%, so this is not that much of a substantive change.

**Major change 2:** Age_derived has been split into age_cy (age at end of calendar year) and age_fy (age at end of fiscal year).

Example: A member is born September 1st, 2019. For 2020,
	age_cy = age on 12/31/2020 = 1
	age_fy = age on 08/31/2020 = 0

### Yearly Table:
Added enrl_months_dual and enrl_months_nondual, which are just what they sound like – the number of months a member was dually enrolled or not dually enrolled for that calendar year

Fiscal_year has been deleted from this table because it really don’t make any sense for it to exist here.

Previously, HTW and DUAL were both being cleaned by the ‘most prevalent, then most recent’ rule which actually conflicts with what what the logic should be.

Example:
Previously, someone who was enrolled in HTW for 3 months and STAR for 9 months would count as having been enrolled in STAR for 12 months for a given year. However, this has been changed so that the member would have two rows on the yearly table

 | Data_source  | 	Member_id	 | 	months |
 | ------------ | ------------ | ------- |
 | mdcd	 | 	12345		 | 	9 |
 | mhtw	 | 	12345		 | 	3 |

Dual only had a slight change, which is in the case of ties. For example, previously, if someone had been enrolled 6 months dual and 6 months nondual with nondual enrollment in December (most recent), then they would be marked as nondual the whole year. The modified logic is:

If enrl_months_dual >= enrl_months_nondual, then member is marked as dual for the year (made consistent with 5 Agencies logic)

### Fiscal Yearly Table:
This is a new table. Structure and logic is the same as yearly table, including new columns. Year (meaning calendar_year) has been deleted from this table as it also does not make sense to have calendar year in a fiscal_year table.

This table currently only has 3 partitions:
	mdcd: general Medicaid
	mcpp: CHIP Perinatal
	mhtw: Healthy Texas Women

There are no plans to convert any other data sources to a fiscal-yearly structure.

On the to-do list but not yet implemented:
Identify claims generated by members enrolled in CHIP Perinatal and HTW and change their data sources accordingly.

Update the ERD Column Maps to reflect changes

(Time permitting) Recreate DW and
	Change data_source to varchar instead of bpchar(4)
	Change column order to make more sense

### Claims and pharmacy tables
The data source for claim_header, claim_detail, claim_diag, claim_icd_proc, and pharmacy_claims have all been changed to match the data source according to the monthly enrollment table (04-04-2023)

### QA:
Jeff and I both independently implemented the logic on both the SPC side and TACC side. Spot-checking yearly records showed this mismatch rate out of a 500,000 row comparison:

Plan type mismatches are the highest prevalence, and are because on SPC-side the rules for one row per one member-year-month are not as strict as on the DW side.
The other mismatches all cascade from that one difference. There may also be a very small number of age mismatches because of the difference in code used

DW:
`extract( years from age(a.fy_end_date, dob)) as age_fy`

SPC:
`Convert(int,round(datediff(month,convert(date,DOB,110),convert(date,CONCAT(ENRL_FY,’0831’),110))/12.,0,1)) as AGE`

Do note that 110/500000 is about 0.022%, which should not impact anyone’s results significantly.
