This work allows the current application version of UrbanSim to produce output for Travel Model Two. We need to build four tables each period the model runs:
* [runNUMBER_maz_data_YEAR.csv](MazDataCsv)
* [maz_marginals.csv](MazMarginalsCsv)
* [taz_marginals.csv](TazMarginalsCsv)
* [county_margnials.csv](CountyMarginalsCsv)

### Other Stuff
* Cleaning drop megaparcel (14112903426942, 2048931)

## New Tables
* maz_geography.csv: maz, taz2, sd22, county
* empsh_fr_empsix.csv: empsh BY empsix, year; proportion of empsix cat
* maz_forecast_inputs.csv: maz attrs static and external forecast