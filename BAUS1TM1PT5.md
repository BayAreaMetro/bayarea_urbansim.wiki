Here we are redoing some of the recently added postprocessing that was built for the MAZs and the TAZ2s at the TAZ1454 summary level. We want to add some new variables to the [run#]_taz_summaries_[year].csv files while keeping all the old ones (some names are similar so we need to keep the separate). The new vars are for the new synthetic population using PopulationSim. Some old variables will also continue to be used while others are only useful for the old PopSyn approach.

## New Variables
### From previous maz summaries
* **HH**
* **POP**
### From previous maz marginals
* **hh_size_1**:	
* **hh_size_2**	
* **hh_size_3** 		
* **hh_size_4_plus**
* **gq_num_hh**	
* **gq_type_univ**
* **gq_type_mil**	
* **gq_type_othnon**
* **hh_inc_30**
* **hh_inc_30_60**	
* **hh_inc_60_100**
* **hh_inc_100_plus**
* **hh_wrks_0**	
* **hh_wrks_1**
* **hh_wrks_2**
* **hh_wrks_3_plus**
* **pers_age_00_19**
* **pers_age_20_34**
* **pers_age_35_64**
* **pers_age_65_plus**
* **hh_kids_no**
* **hh_kids_yes**