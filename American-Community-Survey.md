
American Community Service (ACS)

* Source: https://www.census.gov/data/developers/data-sets/acs-5year.html
* Columns:
  * GEOID_P (chr) (i.e., place FIPS code)
  * year (num)
  * employment (num)
    * ACS 5-Year Data Profile
      * DP03_0004E: Estimate!!EMPLOYMENT STATUS!!Population 16 years and over!!In labor force!!Civilian labor force!!Employed)
  * higherEd (num)
    * ACS 5-Year Data Profile
        * (2009-2018) DP02_0067PE: Percent Estimate!!EDUCATIONAL ATTAINMENT!!Population 25 years and over!!Bachelor's degree or higher
        * (2019) DP02_0068PE: Percent!!EDUCATIONAL ATTAINMENT!!Population 25 years and over!!Bachelor's degree or higher
  * housingCost (num)
    * ACS 5-Year
      * B25105_001E: Estimate!!Median monthly housing costs
  * housing_units (num)
    * ACS 5-Year Data Profile
      * DP04_0001E: Number!!Estimate!!HOUSING OCCUPANCY!!Total housing units
  * incomeHH (num)
    * ACS 5-Year
      * B19013_001E: Estimate!!Median household income in the past 12 months (in 2009 inflation-adjusted dollars)
  * newAdults (num)
    * ACS 5-Year, sum of the following:
      * B07001_037E: Estimate!!Total!!Moved within same county!!20 to 24 years
      * B07001_038E: Estimate!!Total!!Moved within same county!!25 to 29 years
      * B07001_039E: Estimate!!Total!!Moved within same county!!30 to 34 years
      * B07001_040E: Estimate!!Total!!Moved within same county!!35 to 39 years
      * B07001_041E: Estimate!!Total!!Moved within same county!!40 to 44 years
      * B07001_053E: Estimate!!Total!!Moved from different county within same state!!20 to 24 years
      * B07001_054E: Estimate!!Total!!Moved from different county within same state!!25 to 29 years
      * B07001_055E: Estimate!!Total!!Moved from different county within same state!!30 to 34 years
      * B07001_056E: Estimate!!Total!!Moved from different county within same state!!35 to 39 years
      * B07001_057E: Estimate!!Total!!Moved from different county within same state!!40 to 44 years
      * B07001_069E: Estimate!!Total!!Moved from different state!!20 to 24 years
      * B07001_070E: Estimate!!Total!!Moved from different state!!25 to 29 years
      * B07001_071E: Estimate!!Total!!Moved from different state!!30 to 34 years
      * B07001_072E: Estimate!!Total!!Moved from different state!!35 to 39 years
      * B07001_073E: Estimate!!Total!!Moved from different state!!40 to 44 years
      * B07001_085E: Estimate!!Total!!Moved from abroad!!20 to 24 years
      * B07001_086E: Estimate!!Total!!Moved from abroad!!25 to 29 years
      * B07001_087E: Estimate!!Total!!Moved from abroad!!30 to 34 years
      * B07001_088E: Estimate!!Total!!Moved from abroad!!35 to 39 years
      * B07001_089E: Estimate!!Total!!Moved from abroad!!40 to 44 years
  * ownerOcc (num)
    * ACS 5-Year
      * B25106_002E: Estimate!!Total!!Owner-occupied housing units
  * rent (num)
    * ACS 5-Year Data Profile
      * DP04_0132E (2009-2014): Number!!Estimate!!GROSS RENT!!Occupied units paying rent!!Median (dollars) 
      * DP04_0134E (2015-2019): Estimate!!GROSS RENT!!Occupied units paying rent!!Median (dollars)
  * unemployment (num)
    * ACS 5-Year Data Profile
      * DP03_0009PE: Percent!!Estimate!!EMPLOYMENT STATUS!!Civilian labor force!!Percent Unemployed
  * workAdults (num)
    * ACS 5-Year Data Profile, sum of the following:
      * DP05_0009PE:Percent!!Estimate!!SEX AND AGE!!Total population!!25 to 34 years
      * DP05_0010PE: Percent!!Estimate!!SEX AND AGE!!Total population!!35 to 44 years
* Temporal information within the data: 2009-2019
* Saved in MySQL as `acs`


***

American Community Service (Clean)

* Source: the dataset above
* Columns:
  * GEOID_P (chr)
  * year (num)
  * employment (num)
  * unemployment (num)
  * housing_units (num)
  * higherEd (num)
  * rent (num)
  * incomeHH (num) (monthly)
  * housingCost (num)
  * ownerOcc (num)
  * newAdults (num)
  * workAdults (num)
* Temporal information within the data: same as above
* Cleaning operations:
  * Dataset-wide replacement of flags -666666666, -888888888, and -999999999 to `NA`
  * Divided "incomeHH" by 12 to turn into monthly
  * Divided "higherEd", "workAdults", and "unemployment" by 100 to turn into percentages
* Saved in MySQL as `acs_clean`