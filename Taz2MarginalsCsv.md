These TAZ2-level variables are used as marginals or contraints for PopulationSim. This table is dependent on calculations in the MazMarginals table so run that one first. The new variables are bolded below. The table should be set up with a row for each TAZ2 and columns for each of these variables. The internal names are constant year-to-year and the table is produced for each forecast year. The divisions below are for clarity but shouldn't be in the table. A template of what the table should look like is at 

### Zone Number
* **TAZ2**	
### Household Income Categories
* **hh_inc_30**	
* **hh_inc_30_60**	
* **hh_inc_60_100**	
* **hh_inc_100_plus**
### Household Worker Count Categories	
* **hh_wrks_0**	
* **hh_wrks_1**	
* **hh_wrks_2**	
* **hh_wrks_3_plus**
### Person Age Categories	
use the HH_size counts for each TAZ (calculated in the MAZ step) to estimate the count of people in each TAZ. Then adjust to meet the 
* **pers_age_00_19**	
* **pers_age_20_34**	
* **pers_age_35_64**	
* **pers_age_65_plus**
### Household Presence of Children	
* **hh_kids_no**	
* **hh_kids_yes**