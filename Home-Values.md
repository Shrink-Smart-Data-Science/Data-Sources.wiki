Home Values

*Large (+50MB) dataset*

* Source: https://www.zillow.com/research/data/
  * Data Type: ZHVI All Homes (SRF, Condo/Co-op) Time Series, Smoothed, Seasonally Adjusted($)
  * Geography: City
* Columns:
  * RegionID
  * SizeRank
  * RegionName
  * RegionType
  * StateName
  * State
  * Metro
  * CountyName
  * 2000-01-31
  * 2000-02-29
  * ...
  * 2021-11-30
  * 2021-12-31
* Temporal information within the data:
  * Oldest date: 2000-01-31
  * Most recent date: 2021-12-31
* Saved in MySQL as `homeValues`
* API Source: N/A, download link is https://files.zillowstatic.com/research/public_csvs/zhvi/City_zhvi_uc_sfrcondo_tier_0.33_0.67_sm_sa_month.csv?
* *Data last updated on February 9, 2022*

***

Home Values (clean)

* Source: dataset above
* Columns:
* Temporal information within the data: same as above
* Cleaning operations
* Saved in MySQL as `ISASP_clean`