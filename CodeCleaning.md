# Code Cleaning

## Cleaning
1. Build separate settings files:
* settings.yaml
* policy.yaml
* hazards.yaml
2. Subdivide data directory
* /data (i.e., still at the top level): 
* /data/accessibility: 
* /data/hazards
* /data/policies: zoning_mods
* /data/control_totals/: 
3. Preprocessing
* Modify building type look up (https://github.com/BayAreaMetro/bayarea_urbansim/blob/54a797b3a23e50bb656998f85b59a0fec1bad0a6/baus/preprocessing.py#L308) so it take detailed two letter codes and turns them into simple two letter codes. Use the lookup table at https://github.com/BayAreaMetro/petrale/blob/master/incoming/dv_buildings_det_type_lu.csv . Incoming codes will be detailed_building_type in first column and want to change to last column "old" for consistency
* Note the suggested tests maybe Clint could do these? https://github.com/BayAreaMetro/bayarea_urbansim/blob/54a797b3a23e50bb656998f85b59a0fec1bad0a6/baus/preprocessing.py#L354
## To Drop (or move to snippets folder in /scrips
1. Preprocessing
* move_jobs_from_portola_to_san_mateo_county

## Zero Out
* correct_base_year_vacancies: want this to do nothing but may be need later (https://github.com/BayAreaMetro/bayarea_urbansim/blob/54a797b3a23e50bb656998f85b59a0fec1bad0a6/baus/preprocessing.py#L182)
## Keep Eye on While Updating Baseyear
* extra four households added (https://github.com/BayAreaMetro/bayarea_urbansim/blob/54a797b3a23e50bb656998f85b59a0fec1bad0a6/baus/preprocessing.py#L131) 
