- Data Source: https://data.iowa.gov/api/odata/v4/uedc-2fk7 
> (Physical and Cultural Geographic Features subset by feature_class equal to Post Offices)
- [Raw Data](https://raw.githubusercontent.com/Shrink-Smart-Data-Science/Data-Sources/master/Data/IowaGov/post_offices.csv)
- Columns: 
  - feature_id (num)
  - feature_name (chr)
  - State (chr)
  - County (Chr)
  - elev_in_m (num)
  - elev_in_ft (num)
  - map_name (chr)
  - lat (num) --coordinate point
  - long (num) --coordinate point
- saved in MySQL db as `physical_and_cultural_geographic_features`
- _Data last updated on November 18, 2020_

We may want to calculate out for each city the distance to the nearest post office. We may also want to add in services e.g. boxes, passports, etc. to calculate distance to these other service options.