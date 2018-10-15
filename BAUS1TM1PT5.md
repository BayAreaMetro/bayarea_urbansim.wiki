Here we are redoing some of the recently added postprocessing that was built for the MAZs and the TAZ2s at the TAZ1454 summary level. We want to add some new variables to the taz_summaries.csv files while keeping all the old ones (some names are similar so we need to keep the separate). The new vars are for the new synthetic population using PopulationSim. Some old variables will also continue to be used while others are only useful for the old PopSyn approach.

## New Variables
### From previous maz summaries
* **HH**
* **POP**
### From previous maz marginals
* **hh_size_1**: same  as before	
* **hh_size_2**	
* **hh_size_3** 		
* **hh_size_4_plus**
* **gq_num_hh**	the GQ ones are calculated by summing the MAZs in each TAZ1454 using maz22_taz1454_lookup.csv
* **gq_type_univ**
* **gq_type_mil**	
* **gq_type_othnon**
### From previous taz2 marginals
* **hh_wrks_0**	same as before
* **hh_wrks_1**
* **hh_wrks_2**
* **hh_wrks_3_plus**
* **hh_kids_no** same as before
* **hh_kids_yes**