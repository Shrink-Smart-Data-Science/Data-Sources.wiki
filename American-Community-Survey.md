
American Community Service (ACS)

* Source: https://www.census.gov/data/developers/data-sets/acs-5year.html
* Columns:
  * GEOID_P (chr)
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
    * ACS 5-Year
      * B25106_002E: Estimate!!Total!!Owner-occupied housing units
  * incomeHH (num)
    * ACS 5-Year
      * B19013_001E: Estimate!!Median household income in the past 12 months (in 2009 inflation-adjusted dollars)
  * newAdults (num)
  * ownerOcc (num)
  * rent (num)
  * unemployment (num)
    * ACS 5-Year Data Profile
      * DP03_0009PE: Percent!!Estimate!!EMPLOYMENT STATUS!!Civilian labor force!!Percent Unemployed
  * workAdults (num)
* Temporal information within the data: 2009-2019
* Saved in MySQL as `acs`


***

American Community Service (Clean)

* Source: same as above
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