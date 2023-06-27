# Summary

Much of our work involves reporting based on location. Most of our data's location information comes in the form of 5-digit zip codes. Zip codes can map to several different other geographic definitions, such as county, CBSA (core based statistical areas), ZCTA (zip code tabulation areas), among others. 

Data for our crosswalks primarily comes from [HUD](https://www.huduser.gov/portal/datasets/usps_crosswalk.html), the US Dept of Housting and Urban Development. We have specific data on Texas House and Senate Districts which were downloaded from [here](https://redistricting.capitol.texas.gov/Current-districts).

In the database we have both _summary_ tables and the _full_ HUD data if you want specifics by year or to find detail on a zip code, for example if you want to do weighting. 

A few important things to know about zip codes:

* Zip codes are not areas. They do not have a geographical definition (ZCTA do). Zip codes are postal routes. 
* Zip codes may span multiple counties or CBSA. They _may_ have many-to-many relationships.
* Zip codes change over time 

# Zip Code Summary Reference Table

Because we are often doing general reporting, and zip codes may have several many-to-many relationships, it is useful to use a summary table. Mapping 5-digit zip code to the county it most likely is located in is _good enough_. 

How important capturing the nuance of zip codes is depends on the project. The many to many issues could introduce a lot of unnecessary logic to a simple report, whereas a research study might need the specific zip code mapping for a given year. 

In order to make life easier, in the `reference_tables` schema, there is a table `ref_zip_code` that has boiled down Housing and Urban Development crosswalks into a one-to-one mapping table. (Note this table also exists on the SQL Server in `CHCDWORK.dbo.ref_zip_code`). The reference table contains: 

* `zip`: a unique 5-digit identifier
* `county_fips`: a unique integer identifier for each county
* `county_name`: the name that the FIPS code refers to
* `zcta`: a 5-digit code that maps to an actual areal representation (is an actual area) that maps to zip codes. Often this may be the same as the zip code, often it is not.
* `city`
* `state`: Two letter acronym, e.g., "TX"

The source data is given by year. So the value for `county_fips` in the `ref_zip_code`: for each zip code, the count for each county that might be mapped to that county was taken across all years. Then the most common county value was taken. This is our approximation of the _most likely_ county for that zip code. 

## Usage

**Joining on county name is a big No-no!!!** Sometimes you get source data that makes it necessary, but avoid it like the plague. County names may be spelled different ways in different source data. FIPS codes are unique integer values that specify counties. **Always**, if possible, join on FIPS, and you can use county names at the very end of your analytics process. The county names for the `ref_zip_code` come from: `crosswalk.fips_countynames`

# Crosswalk Schema

If you want full crosswalk data on the Greenplum, you can use the `crosswalk` schema to get information on a yearly basis. They are crosswalks that go from zip to different other location definitions:

* `crosswalk.zip_cbsa`
* `crosswalk.zip_cbsa_div`
* `crosswalk.zip_cd`
* `crosswalk.zip_county`
* `crosswalk.zip_tract`
* `crosswalk.zipcodetozctacrosswalk`
* `crosswalk.tx_house_districts`
* `crosswalk.tx_senate_districts`

There are also "backwards" crosswalks that go from the other locations to zip codes. 

* `crosswalk.cbsa_div_zip`
* `crosswalk.cbsa_names`
* `crosswalk.cbsa_zip`
* `crosswalk.cd_zip`
* `crosswalk.county_zip`
* `crosswalk.tract_zip`

Names tables:
 * `crosswalk.fips_countynames`


# TODO: GIS

If you want to get actual GIS data for a report or study, you can join information from 

