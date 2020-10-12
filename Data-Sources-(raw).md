For each data source, provide a list of
- source
- column names, types, 
- spatial resolution(s) of the overall dataset (gps, address, zip-9, zip-5)
- any obvious data quality issues

e.g.

Assisted Living Facilities
- Source: https://data.iowa.gov/api/odata/v4/67aj-bdft
- Columns:
  - program_name (chr)
  - dementia_specific (yes/no)
  - certification (chr)
  - occupancy (int)
  - county (chr)
  - adminfirstname (chr)
  - adminlastname (chr)
  - phone (chr)
  - fax (chr)
  - email (chr)
  - location1 (chr) (GPS, partially incomplete)
  - address (chr)
  - city (chr)
  - state (chr)
  - zip (chr) (mix of zip-5, zip-9)
- duplicated columns (from api?) and missing GPS information. Addresses are sometimes PO Box.
- saved in MySQL db as `assisted_living_mysql`
