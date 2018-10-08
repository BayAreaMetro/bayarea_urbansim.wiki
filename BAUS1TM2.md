_Please do this work in the new_maz branch._ This work allows the current application version of UrbanSim to produce output for Travel Model Two. These table are much like the existing taz summary tables produced each forecast year in that they simply summarize sum data but also apply simple logic or equations to produce other results. We need to build four tables each period the model runs (with NUMBER equaling the current run number and YEAR equally the current forecast year) and place them in the /runs directory:
* [runNUMBER_maz_summaries_YEAR.csv](MazSummariesCsv)
* [runNUMBER_maz_marginals_YEAR.csv](MazMarginalsCsv)
* [runNUMBER_taz2_marginals_YEAR.csv](Taz2MarginalsCsv)
* [runNUMBER_county_marginals_YEAR.csv](CountyMarginalsCsv)

### Other Stuff
* Cleaning drop megaparcel (14112903426942, 2048931)

## New Tables
* maz_geography.csv: maz, taz2, sd22, county
* empsh_fr_empsix.csv: empsh BY empsix, year; proportion of empsix cat
* maz_forecast_inputs.csv: maz attrs static and external forecast