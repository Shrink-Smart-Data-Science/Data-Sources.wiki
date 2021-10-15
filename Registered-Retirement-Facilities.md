Registered Retirement Facilities
- Source: https://data.iowa.gov/Regulation/Registered-Retirement-Facilities-in-Iowa/cvnj-m3t8
- [Raw Data](https://raw.githubusercontent.com/Shrink-Smart-Data-Science/Data-Sources/master/Data/IowaGov/retirement_homes.csv)
- [Summarized Data](https://raw.githubusercontent.com/Shrink-Smart-Data-Science/Data-Sources/master/Data/retirement_home_zip.csv)
- Columns:
  - company_name (chr)       
  - mailing_address1 (chr) 
  - mailing_city (chr) 
  - mailing_state (chr) 
  - mailing_zip (chr) -- 5 digit and 9 digit codes
  - business_phone (chr)                
  - business_email (chr)                    
  - physical_location (chr) -- location coordinates
- Temporal information within the data: n/a
- saved in MySQL db as `registered_retirement_facilities`
- API Source: https://data.iowa.gov/api/odata/v4/cvnj-m3t8
- _Data last updated on May 18, 2021_

We may need to aggregate this as # beds, if we can get the information from some other source. It would be more useful that way, at least. 