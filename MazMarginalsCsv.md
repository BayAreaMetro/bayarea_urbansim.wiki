These MAZ-level variables are used as marginals or contraints for PopulationSim. The new variables are bolded below. The table should be set up with a row for each MAZ and columns for each of these variables. The internal names are constant year-to-year and the table is produced for each forecast year. The divisions below are for clarity but shouldn't be in the table. A template of what the table should look like is at 






### Zone number HH sum
* **MAZ**: integer, from data/parcels_geography.csv 
* **num_hh**: simple sum of number of households (in any income category) in that MAZ
### HH size.	
if no shr for that maz (#DIV/0! in the table) then use regional average
* **hh_size_1**	
* **hh_size_2**	
* **hh_size_3**	
* **hh_size_4_plus**
### Group Quarters	
* **gq_num_hh**	
* **gq_type_univ**
* **gq_type_mil**	
* **gq_type_othnon**