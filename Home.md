# Horizon Strategies Implemented by Urban Modeling Team ( [] is may not happen )
* [Change Horizon Zoning](HorizonRezone)

* A-1 STREAMLINE ADU: use GIS to calculate how many could fit per city; multiply by expected city-level utilization rate; put final count in table; test to make sure it's happening
* A-4: USE MALLS AND OFFICE PARKS: refine development projects table with original shift in mind

* V-1 EXPAND CONSTRUCTION WORKFORCES: decrease costs 3%
* A-7 ALLOW DIVERSE HOUSING AROUND STATIONS: upzone TPAs, catalysts, hra (GET NEW STATIONS FROM TRANSPORT AT END OF APRIL OR SO
* D-8 ALLOW AFFORDABLE HOUSING IN AREAS OF HIGH OPPORTUNITY: what does this mean; what is the zone?
* D-7 REQUIRE 20% OF ALL NEW HOUSING AFFORDABLE: set all cities to have 20% inclusionary; calc impact on affordability
* A-8 RAISE TAXES FOR AFFORDABLE PRODUCTION AND PRESERVATION (ONLY IN CAG AND BTF): develop a split cost to allow more construction as a proxy for purchase/rehab; add to bond measure and test; incorporate tax impact into market-based affordability

* D-6 INCREASE RENTER PROTECTIONS: decrease movement rate; can we break out by quartile?

* H-4 DISASTER RECOVERY FINANCING: subsidize construction in hard hit earthquake areas through a bond

* H-9 EXPAND SEISMIC/FIRE FINANCING (ONLY IN CAG AND BTF): set an explicit retrofitted flag that disallows earthquake destruction (but leave initial probabilities the same)

* H-7 PARTIALLY ADAPT TO SLR: enter new parcel lookup with some losses eliminated
* H-8 FULLY ADAPT TO SLR (ONLY IN CAG AND BTF): turn off model


* H-2 REGIONAL MEASURE FOR PARKS, AG (ONLY IN CAG AND BTF): downzone ag land

* V-7 DECONCENTRATE JOBS: put additional caps on central cities; decrease grp and incomes; increase incommute

* [A-2 USE PUBLIC LAND: ]
* [A-5 USE EXCESS PARKING: ]

# UrbanSim 2.0 Workplan
### Overview
* We want to add stability and clarity to the current code. Also, we will be pushed to add more features.
### Model System
* Python 3 (40 hours): convert bayarea_urbansim to python3. Must be timed with UDST core software
* Baseyear 2015
* Clean code
* Stochasticity/Volatility
* Documentation
* Calibration and Validation
### Households
* Solve old units removal problem
* Complete UAL work on units, tenure, etc
* Stickier neighborhood composition
* More segmentation
### Employees
### Developer Model
* Fees
* City openness to development rating
* Returns to Scale

-----------------------------------

# Upgrades to Date

### Conor
* [Multiple Logsums](MultipleLogsums)
* [Move More Stuff into Scenario Framework](ScenarioFrameAdds)
* [Allow Minimum Density Requirement](MinimumDensities)
-----------------------------------
### Other
* [Things that can be set for a particular scenario](ScenarioLevers)
* [New Residential Hedonic](HedonicTwo)
* [BAUS1 TM1PT5 Compatibility](BAUS1TM1PT5)
* [BAUS1 TM2 Compatibility](BAUS1TM2)
* [Retail Shift Strategy](RetailShift)
* [AV Impacts on Parking](AvPkg)
* [Horizon Scenarios](HorizonScenarios)
* [Higher Res Price Shifter](PriceShifter)
* [Hazards Changes](HazardsChanges)
* [Trying Out Policy Levers](Levers)
-------------------------------------

* [General Changes](GeneralChanges)
* [Housing Changes](HousingChanges)
* [Employment Changes](EmploymentChanges)

* [Output Changes](OutputChanges)