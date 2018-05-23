This work allows the current application version of UrbanSim to produce output for Travel Model Two. We need to build four tables:
* [maz_data.csv](MazDataCsv)
* [maz_marginals.csv](MazMarginalsCsv)
* [taz_marginals.csv](TazMarginalsCsv)
* [county_margnials.csv](CountyMarginalsCsv)

* [Simple models to produce MAZ-level variables](BAUS1TM2maz)
* [Simple models to produce TAZ2-level variables](BAUS1TM2taz2)
* Region-level variables (occ and age) move directly from REMI to TM2 unless done at county level; then we need to scale them cause they are coounts
* Cleaning drop megaparcel (14112903426942, 2048931)

## New Tables
* maz_geography.csv: maz, taz2, sd22, county
* empsh_fr_empsix.csv: empsh BY empsix, year; proportion of empsix cat
* maz_forecast_inputs.csv: maz attrs static and external forecast