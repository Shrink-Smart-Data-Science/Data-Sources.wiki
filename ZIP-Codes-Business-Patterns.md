ZIP Codes Business Patterns (ZBP) (clean)

*Large (+20MB) dataset*

* Source: https://www.census.gov/data/developers/data-sets/cbp-nonemp-zbp/zbp-api.html
* Columns:
  * year (num)
  * GEOID_Z (chr) (i.e., Census 5-Digit ZIP Code Tabulation Area (ZCTA5))
  * NAICS_name (chr)
  * NAICS_code (chr)
  * employment_size (chr)
  * establishments (num)
  * employees (num)
  * payroll_annual (num)
* Temporal information within the data: 2007-2019
* Cleaning operations:
  * "NAICS_name" reconciles original "NAICS_TTL", "NAICS2012_TTL", and "NAICS2017_LABEL" column names
  * "NAICS_code" reconciles original "NAICS1997", "NAICS2002", "NAICS2007", "NAICS2012", and "NAICS2017" column names
  * "employment_size" reconciles "EMPSZES_TTL" and "EMPSZES_LABEL" column names
  * Homogenized factor values in "employment_size" and "NAICS_name" columns (which differed across years)
* Saved in MySQL as `zbp_clean`
* API Source: see "Source"
* *Data last updated on November 16, 2021*
