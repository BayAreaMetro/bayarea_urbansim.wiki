These also provide some population synthesizer constraints. 

### County
* **county**: in data/maz_geography.csv	
### Occupation Categories
Again the 2-part approach:
1. County-level proportions of employed residents in each occupation from bayarea_urbansim/data/county_forecast_inputs.csv
2. Region-wide forecast in regional_employment_forecast.csv [need to create]
* **pers_occ_management**: 	
* **pers_occ_professional**	
* **pers_occ_services**
* **pers_occ_retail**	
* **pers_occ_manual**	
* **pers_occ_military**	
### Group Quarters
* **gq_num_hh**: For this one just sum all the three types of group quarters from the MAZs into a single total for each county 