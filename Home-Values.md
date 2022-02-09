Home Values

*Large (+50MB) dataset*

* Source: https://www.zillow.com/research/data/
  * Data Type: ZHVI All Homes (SRF, Condo/Co-op) Time Series, Smoothed, Seasonally Adjusted($)
  * Geography: City
* Columns:
  * RegionID (num)
  * SizeRank (num)
  * RegionName (chr)
  * RegionType (chr)
  * StateName (chr)
  * State (chr)
  * Metro (chr)
  * CountyName (chr)
  * 2000-01-31 (num)
  * 2000-02-29 (num)
  * ...
  * 2021-11-30 (num)
  * 2021-12-31 (num)
* Temporal information within the data:
  * Oldest date: 2000-01-31
  * Most recent date: 2021-12-31
* Saved in MySQL as `homeValues_zillow`
* API Source: N/A, download link is https://files.zillowstatic.com/research/public_csvs/zhvi/City_zhvi_uc_sfrcondo_tier_0.33_0.67_sm_sa_month.csv
* *Data last updated on February 9, 2022*

***

Home Values (clean)

*Note: minor data cleaning still in progress (02/09/2022)*

* Source: dataset above
* Columns:
  * year (num)
  * month (num)
  * day (num)
  * place (chr)
  * GEOID_P (chr) (i.e., place FIPS)
  * ZHVI (num) 
* Temporal information within the data: same as above
* Cleaning operations:
  * Kept only data for Iowa
  * Transformed columns with ZHVI values from wide to long
  * Separated "date" into "year", "month", and "day"
  * Renamed "place" = "RegionName"
  * Appended unique identifier GEOID_P based on city names
* Saved in MySQL as `homeValues_zillow_clean`
