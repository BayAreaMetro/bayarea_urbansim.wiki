This work allows the current application version of UrbanSim to produce output for Travel Model Two. We need to build four tables each period the model runs (with NUMBER equaling the current run number and YEAR equally the current forecast year):
* [runNUMBER_maz_data_YEAR.csv](MazDataCsv)
* [runNUMBER_maz_marginals_YEAR.csv](MazMarginalsCsv)
* [runNUMBER_taz_marginals_YEAR.csv](TazMarginalsCsv)
* [runNUMBER_county_marginals_YEAR.csv](CountyMarginalsCsv)

### Other Stuff
* Cleaning drop megaparcel (14112903426942, 2048931)

## New Tables
* maz_geography.csv: maz, taz2, sd22, county
* empsh_fr_empsix.csv: empsh BY empsix, year; proportion of empsix cat
* maz_forecast_inputs.csv: maz attrs static and external forecast