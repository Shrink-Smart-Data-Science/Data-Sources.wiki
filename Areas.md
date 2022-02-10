Areas ("zipcode" *intersected with* "place")

* Source: see [Shapefiles](Shapefiles)
* Columns:
  * year (num)
  * GEOID_P (chr) (i.e., place FIPS)
  * place (chr)
  * GEOID_Z (chr) (i.e., Census 5-Digit ZIP Code Tabulation Area (ZCTA5))
  * area (num)
* Temporal information within the data: time series corresponding to [Shapefiles](Shapefiles) years
* Saved in MySQL as `area_zipPlace`
* API Source: see [Shapefiles](Shapefiles)
* *Data last updated: see [Shapefiles](Shapefiles)*

***

Areas ("school district" *intersected with* "place")

* Source: see [Shapefiles](Shapefiles)
* Columns:
  * year (num)
  * GEOID_P (chr) (i.e., place FIPS)
  * place (chr)
  * GEOID_S (chr) (i.e., UNSDLEA, the current unified school district local education agency code)
  * school (chr)
  * area (num)
* Temporal information within the data:  time series corresponding to [Shapefiles](Shapefiles) years
* Saved in MySQL as `area_schoolPlace`
* API Source: see [Shapefiles](Shapefiles)
* *Data last updated: see [Shapefiles](Shapefiles)*

***

Areas ("county" *intersected with* "place")

* Source: see [Shapefiles](Shapefiles)
* Columns:
  * year (num)
  * GEOID_P (chr) (i.e., place FIPS)
  * place (chr)
  * GEOID_C (chr) (i.e., county FIPS)
  * county (chr)
  * area (num)
* Temporal information within the data:  time series corresponding to [Shapefiles](Shapefiles) years
* Saved in MySQL as `area_countyPlace`
* API Source: see [Shapefiles](Shapefiles)
* *Data last updated: see [Shapefiles](Shapefiles)*