Shapefiles

We used the Census Bureau TIGER/Line Shapefiles to obtain unique identifiers for the different geopolitical regions, identify regions of influence beyond the Iowa border, and perform visualizations. Moreover, we use shapefile intersections to perform change of support.

* Source: https://www.census.gov/geographies/mapping-files/time-series/geo/tiger-line-file.html
* Layer types:
  * "ZIP Code Tabulation Areas"
  * "Places"
  * "Unified School Districts"
  * "Counties (and equivalent)"
  * "States (and equivalent)"
  * "ZIP Code Tabulation Areas" *intersected with* "Places"
  * "Unified School Districts" *intersected with* "Places"
  * "Counties (and equivalent)" *intersected with* "Places"
* Temporal information within the data: 2007-2020
* Saved in Cybox at "Datasets/0. variables/shapefiles"
* API Source: ftp://ftp2.census.gov/geo/tiger
* *Data last updated on October 13, 2021*

The shapefiles are not in MySQL due to their multi-file nature. However, see
* [Unique Identifiers](Unique-Identifiers) if interested in a time series listing of geopolitical region names and ids or
* [Areas](Areas) if interested in a time series of areas created based on the foregoing shapefiles.