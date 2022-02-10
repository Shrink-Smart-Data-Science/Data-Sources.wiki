Unique Identifiers (place)

* Source: see [Shapefiles](Shapefiles)
* Columns:
  * year (num)
  * GEOID_P (chr) (i.e., place FIPS)
  * place (chr)
* Temporal information within the data: time series corresponding to [Shapefiles](Shapefiles) years
* Saved in MySQL as `keys_place`
* API Source: see [Shapefiles](Shapefiles)
* *Data last updated: see [Shapefiles](Shapefiles)*

***

Unique Identifiers (zip)

* Source: see [Shapefiles](Shapefiles)
* Columns:
  * year (num)
  * GEOID_Z (chr)  (i.e., Census 5-Digit ZIP Code Tabulation Area (ZCTA5))
* Temporal information within the data: time series corresponding to [Shapefiles](Shapefiles) years
* Saved in MySQL as `keys_zip`
* API Source: see [Shapefiles](Shapefiles)
* *Data last updated: see [Shapefiles](Shapefiles)*

***

Unique Identifiers (school)

* Source: see [Shapefiles](Shapefiles)
* Columns:
  * year (num)
  * NCES ID (chr) (i.e., UNSDLEA, the current unified school district local education agency code) (a.k.a., GEOID_S)
  * State Agency ID (chr) (i.e., school district unique id maintained by Iowa) (a.k.a., District) 
  * Agency Name (chr)
* Temporal information within the data: time series corresponding to [Shapefiles](Shapefiles) years
* Saved in MySQL as `keys_school`
* API Source: see [Shapefiles](Shapefiles)
* *Data last updated: see [Shapefiles](Shapefiles)*

***

Unique Identifiers (county)

* Source: see [Shapefiles](Shapefiles)
* Columns:
  * year (num)
  * GEOID_C (chr) (i.e., county FIPS)
  * county (chr)
* Temporal information within the data: time series corresponding to [Shapefiles](Shapefiles) years
* Saved in MySQL as `keys_county`
* API Source: see [Shapefiles](Shapefiles)
* *Data last updated: see [Shapefiles](Shapefiles)*

***

Unique Identifiers ("zipcode" intersected with "place")

* Source: see [Shapefiles](Shapefiles)
* Columns:
  * year (num)
  * GEOID_P (chr) (i.e., place FIPS)
  * place (chr)
  * GEOID_Z (chr)  (i.e., Census 5-Digit ZIP Code Tabulation Area (ZCTA5))
* Temporal information within the data: time series corresponding to [Shapefiles](Shapefiles) years
* Saved in MySQL as `keys_zip_place`
* API Source: see [Shapefiles](Shapefiles)
* *Data last updated: see [Shapefiles](Shapefiles)*

***

Unique Identifiers ("county" intersected with "place")

* Source: see [Shapefiles](Shapefiles)
* Columns:
  * year (num)
  * GEOID_P (chr) (i.e., place FIPS)
  * place (chr)
  * GEOID_C (chr) (i.e., county FIPS)
  * county (chr)
* Temporal information within the data: time series corresponding to [Shapefiles](Shapefiles) years
* Saved in MySQL as `keys_county_place`
* API Source: see [Shapefiles](Shapefiles)
* *Data last updated: see [Shapefiles](Shapefiles)*