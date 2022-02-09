Childcare Facilities

* Source: https://ccmis.dhs.state.ia.us/clientportal/ProviderSearch.aspx
* Columns:
  * COUNTY (chr)
  * COMMUNITY (chr)
  * PROVIDER TYPE (chr)
  * DHS PROVIDER ID (num)
  * PROVIDER BUSINESS NAME (chr)
  * PROVIDER LAST NAME (chr)
  * PROVIDER FIRST NAME (chr)
  * IS ACTIVE CCAProvider (chr)
  * PROVIDER LOCATION ADDRESS #1 (chr)
  * PROVIDER LOCATION ADDRESS #2 (chr)
  * PROVIDER ZIP CODE (chr)
  * PROVIDER PHONE NUMBER (chr)
  * PROVIDER LIC/REG ISSUE DATE (chr)
  * PROVIDER LIC/REG EXPIRE DATE (chr)
  * PROVIDER CAPACITY (chr)
  * PROVIDER QRS RATING (num)
  * CCR&R WEBSITE (chr)
* Temporal information within the data: N/A, dataset is listing of currently active facilities
* Saved in MySQL as `childcare_facilities`
* API Source: N/A, scraped data
* *Data last updated on May 28, 2021*


***

Childcare Facilities (Clean)

Clean version of aforementioned dataset.

* Sources:
  * Same as above
  * https://childcarecenter.us/ for some missing capacity numbers
* Columns:
  * id (num)
  * name (chr)
  * type (chr)
  * capacity (num)
  * rating (num)
  * IS ACTIVE CCAProvider (chr)
  * street (chr)
  * GEOID_P (chr) (i.e., city FIPS code) (city unique identifier)
  * zip (num)
  * location (chr)
* Cleaning operations:
  * Reconcile "PROVIDER LOCATION ADDRESS #1" and "PROVIDER LOCATION ADDRESS #2" fields into new "street" field
  * Rename columns:
    * "id" = "DHS PROVIDER ID", 
    * "name" = "PROVIDER BUSINESS NAME"
    * "type" = "PROVIDER TYPE"
    * "capacity" = "PROVIDER CAPACITY"
    * "rating" = "PROVIDER QRS RATING"
    * "place" = "COMMUNITY", "zip" = "PROVIDER ZIP CODE"
  * place: fixed typos and homogenized prefixes (e.g., Mt vs Mount)
  * street: fixed typos in preparation for geocoding
  * location: geocoded (i.e., lat/lng) version of street
* Saved in MySQL as `childcare_facilities_clean`



***

Childcare Facilities (Imputed)

Same as clean version above except for data imputation.

* Imputed columns:
  * capacity: any `NA` entries remaining were imputed with mean response of gaussian additive model on log population
* Saved in MySQL as `childcare_facilities_clean_imp`