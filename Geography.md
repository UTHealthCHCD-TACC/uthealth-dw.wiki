# Summary

Much of our work involves reporting based on location. Most of our data's location information comes in the form of 5-digit zip codes. Zip codes can map to several different other geographic definitions, such as county, CBSA (core based statistical areas), ZCTA (zip code tabulation areas), among others. 

Data for our crosswalks primarily comes from [HUD](https://www.huduser.gov/portal/datasets/usps_crosswalk.html), the US Dept of Housting and Urban Development. We have specific data on Texas House and Senate Districts which were downloaded from [here](https://redistricting.capitol.texas.gov/Current-districts).

In the greenplum database we have both _summary_ tables and the _full raw_ HUD data that is yearly. The raw data is reported by HUD quarterly, but we use the last the data from the last quarter of each year as the data for the year.  

A few important things to know about zip codes:

* Zip codes are not areas. They do not have a geographic boundary (ZCTA do, more on that later). Zip codes are postal routes. 
* Zip codes may span multiple counties or CBSA. They _may_ have many-to-many relationships.
* Zip codes change over time 

There are 9-digit zip codes, but that is not covered here, as 5-digit is sufficient for the majority of our reporting and is what is commonly provided by data sources. 

### Acronyms

* `CBSA`: "Core-based statistical area (CBSA) is a U.S. geographic area defined by the Office of Management and Budget (OMB) that consists of one or more counties (or equivalents) anchored by an urban center of at least 10,000 people plus adjacent counties that are socioeconomically tied to the urban center by commuting." **Rural areas do not have CBSA. MSA's are a type of CBSA. They have a core population of >50,000.**
* `CBSA_DIV`: In 2017, HUD introduced CBSA Divisions that partitioned some larger CBSAs into more "divisions." For example: Dallas FortWorth-Arlington, TX was split into Dallas-Plano-Irving, TX and FortWorth-Arlington-Grapevine, TX. The parent CBSA is still present, it can just be broken down further if wanted. There are no CBSA divisions in the Houston area, the only one in Texas is Dallas.
* `ZCTA`: "ZIP Code Tabulation Areas (ZCTAs) are generalized areal representations of United States Postal Service (USPS) ZIP Code service areas." **They are polygons, so you can map them.** 
* `FIPS`: Fips codes are the true unique identifier of a county. Use this for joining any county datasets, not names. 


# Zip Code Summary Reference Table

Because we are often doing general reporting, and zip codes may have several many-to-many relationships, it is useful to use a summary table that gives the _most likely_ county for a given zip code. Mapping 5-digit zip code to the county it most likely "in" is _good enough_ in many situations.

How important capturing the nuance of zip codes is depends on the project. The many-to-many issues could introduce a lot of unnecessary logic to a simple report, whereas a research study might need the specific zip code mapping for a given year, or you may need to do weighting. 

In order to make life easier, in the `reference_tables` schema, there is a table `ref_zip_code` that has boiled down Housing and Urban Development crosswalks into a one-to-one mapping table. (**Note this table also exists on the SQL Server in `CHCDWORK.dbo.ref_zip_code`**). The reference table contains: 

* `zip`: a unique 5-digit identifier
* `county_fips`: a unique integer identifier for each county
* `county_name`: the name that the FIPS code refers to
* `zcta`: a 5-digit code that maps to an actual areal representation (is an actual area) that maps to zip codes. Often this may be the same as the zip code, often it is not.
* `city`
* `state`: Two letter acronym, e.g., "TX"
* `cbsa`: core based statistical area. Note: not all zip codes have these.
* `last_update`: the last time this table was updated

## Methodology

* For each year: when a zip is split between multiple counties/other areas, take the area with the highest proportion of zip living in the area, given by `tot_ratio` in the raw data in `crosswalk` schema. We do this because there may be instances where .03 of the population lives in one county and .93 in another. 
* Then, across all years, get the most common other area and use that as the summary value for the refence table. 
* Join all of the "most common" tables together into the final reference table and add the names

## Usage

**Joining on county name is a big No-no!!!** Sometimes you get source data that makes it necessary, but avoid it like the plague. County names may be spelled different ways in different source data. FIPS codes are unique integer values that specify counties. **Always**, if possible, join on a county FIPS column. You can add county names at the very end of your analytics process. The county names for the `ref_zip_code` come from: `crosswalk.fips_countynames`

# Crosswalk Schema

If you want full crosswalk data on the Greenplum, you can use the `crosswalk` schema to get information on a yearly basis. They are crosswalks that go from zip to different other location definitions. 

* `crosswalk.zip_cbsa`: 
* `crosswalk.zip_cbsa_div`: 
* `crosswalk.zip_cd`: Mapping to US congressional districts. 
* `crosswalk.zip_county`: This is a mapping to the FIPS code, if you want the name of the county, you will need to join to the `crosswalk.fips_countynames` table. 
* `crosswalk.zip_tract`: Mapping to tracts. Probably not used very often.
* `crosswalk.zipcodetozctacrosswalk`: But note, they do not look contiguous, like county shapes, and using them in GIS coding may require some massaging. If you want to get the actual polygons, for example to make a nice table (**in the database!**) you could import into QGIS or R without noodling with shapefiles, we have tables in our PostGIS schema: `gis.zcta510`. 
* `crosswalk.tx_house_districts`: Mapping to TX House districts. Would be useful to use for legislative dashboards without having to process that data outside the database. 
* `crosswalk.tx_senate_districts`: Mapping to TX Senate districts. Would be useful to use for legislative dashboards without having to process that data outside the database. 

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

If you want to get actual GIS data for a report or study, our database contains spatial data operations that use PostGIS. This can be imported into R, QGIS, ArcGIS, or Python to avoid dealing with storing a bunch of shapefiles that take up space and add extraneous import/export steps to geographic work. Spatial data is stored in the `gis` schema on greenplum. 

