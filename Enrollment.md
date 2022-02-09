Enrollment

* Source: https://educateiowa.gov/document-type/public-school-certified-enrollment-summary-district
* Columns:
  * year (chr)
  * District (chr) (i.e., Iowa school district code)
  * Certified Enrollment (num)
  * Total Served Enrollment (num)
* Temporal information within the data:
  * Oldest school year: 2002-03
  * Most recent school year: 2018-19
* Saved in MySQL as `enrollment`
* API Source: N/A, dataset is the aggregation of the excel files available at / downloaded from "Source"
* *Data last updated on August 22, 2021*

***

Enrollment (clean)

* Source: dataset above
* Columns:
  * year (chr)
  * GEOID_S (chr) (i.e., UNSDLEA, the current unified school district local education agency code)
  * Certified Enrollment (num)
  * Total Served Enrollment (num)
* Temporal information within the data: same as above
* Cleaning operations
  * Changed the school district unique identifier from the one maintained by Iowa ("District") to the national one ("GEOID_S")
* Saved in MySQL as `enrollment_clean`