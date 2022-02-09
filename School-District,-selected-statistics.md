School District, selected statistics

* Source: https://nces.ed.gov/ccd/elsi/tablegenerator.aspx
* Columns:
  * "Agency ID - NCES Assigned [District] Latest available year"
  * "Agency Name [District] 2019-20"
  * ...
  * "Agency Name [District] 1996-97"
  * "Total Students All Grades (Excludes AE) [Public School] 2018-19"
  * ...
  * "Total Students All Grades (Excludes AE) [Public School] 1996-97"
  * "Pupil/Teacher Ratio [Public School] 2018-19"
  * ...
  * "Pupil/Teacher Ratio [Public School] 1997-98" 
  * "Total Revenue - Local Sources (TLOCREV) per Pupil (V33) [District Finance] 2017-18"
  * ...
  * "Total Revenue - Local Sources (TLOCREV) per Pupil (V33) [District Finance] 1997-98"
  * "Total Revenue (TOTALREV) per Pupil (V33) [District Finance] 2017-18"
  * ...
  * "Total Revenue (TOTALREV) per Pupil (V33) [District Finance] 1996-97"
  * "Total Current Expenditures (TCURELSC) per Pupil (V33) [District Finance] 2017-18"
  * ...
  * "Total Current Expenditures (TCURELSC) per Pupil (V33) [District Finance] 1996-97"
  * "Total Current Expenditures - Instruction (TCURINST) per Pupil (V33) [District Finance] 2017-18"
  * ...
  * "Total Current Expenditures - Instruction (TCURINST) per Pupil (V33) [District Finance] 1997-98"
  * "Total Expenditures (TOTALEXP) per Pupil (V33) [District Finance] 2017-18"
  * ...
  * "Total Expenditures (TOTALEXP) per Pupil (V33) [District Finance] 1996-97"
* Temporal information within the data: 
  * Oldest school year: 1996-97
  * Most recent school year: 2019-20
* Not saved in MySQL since some column names are too long
* API Source: N/A, specified variables manually in table generator GUI
* *Data last updated on Sep 20, 2021*

***

School District, selected statistics (clean)

* Source: dataset above
* Columns:
  * year (chr)
  * GEOID_S (chr) (i.e., UNSDLEA, the current unified school district local education agency code)
  * Total Students All Grades (Excludes AE) (num)
  * Pupil/Teacher Ratio (num)
  * Total Revenue - Local Sources (TLOCREV) per Pupil (num)
  * Total Revenue (TOTALREV) per Pupil (num)
  * Total Current Expenditures (TCURELSC) per Pupil (num)
  * Total Current Expenditures - Instruction (TCURINST) per Pupil (num)
  * Total Expenditures (TOTALEXP) per Pupil (num)
* Temporal information within the data: same as above
* Cleaning operation: transformed dataset above from wide to long format
* Saved in MySQL as `school_stats_elsi_clean`
