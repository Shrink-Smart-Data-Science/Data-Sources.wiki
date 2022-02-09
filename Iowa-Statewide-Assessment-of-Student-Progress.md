Iowa Statewide Assessment of Student Progress (ISASP)

* Source: https://educateiowa.gov/document-type/proficiency-district
* Columns:
  * year (chr)
  * District (chr) (i.e., Iowa school district code)
  * "Grade X_ELA_Total Tested" (chr) for X in {3, 4, 5, 6, 7, 8, 10, 11}
  * "Grade X_ELA_Proficient" (chr) for X in {3, 4, 5, 6, 7, 8, 10, 11}
  * "Grade X_ELA_Percentage Proficient" (chr) for X in {3, 4, 5, 6, 7, 8, 10, 11}
  * "Grade X_Math_Total Tested" (chr) for X in {3, 4, 5, 6, 7, 8, 10, 11}
  * "Grade X_Math_Proficient" (chr) for X in {3, 4, 5, 6, 7, 8, 10, 11}
  * "Grade X_Math_Percentage Proficient" (chr) for X in {3, 4, 5, 6, 7, 8, 10, 11}
* Temporal information within the data:
  * Oldest school year: 2002-03
  * Most recent school year: 2018-19
* Saved in MySQL as `ISASP`
* API Source: N/A, dataset is the aggregation of the excel files available at / downloaded from "Source"
* *Data last updated on August 18, 2021*

***

Iowa Statewide Assessment of Student Progress (ISASP) (clean)

* Source: dataset above
* Columns:
  * year (chr)
  * GEOID_S (chr) (i.e., UNSDLEA, the current unified school district local education agency code)
  * "Grade X_ELA_Total Tested" (num)
  * "Grade X_ELA_Proficient" (num)
  * "Grade X_ELA_Percentage Proficient" (num)
  * "Grade X_Math_Total Tested" (num)
  * "Grade X_Math_Proficient" (num)
  * "Grade X_Math_Percentage Proficient" (num)
* Temporal information within the data: same as above
* Cleaning operations:
  * Changed the school district unique identifier from the one maintained by Iowa ("District") to the national one ("GEOID_S")
  * Performance stats are numeric (i.e., replaced entries "Small Cell Size" with NA)
* Saved in MySQL as `ISASP_clean`
