MAZ-level variables are used as zone size terms in TM2 and the total HH count is used in the Population Synthesizer.

## Demographic Variables

* HH	Total Households (including group quarters?)
* POP	Total Population (including group quarters?)

## Employment Variables
are built by summarizing the the empsix jobs in an MAZ and then proportioning them to the steelhead categories below using the region-level proportions in employment_controls.csv

### AGREMPN
* ag	Agriculture, forestry, fishing and hunting
* natres	Natural resources
### MWTEMPN
* logis	Logistics services ???
* man_bio	Biotechnology
* man_hvy	Heavy manufacturing
* man_lgt	Light manufacturing
* man_tech	Tech manufacturing
* transp	Transportation and warehousing services ???
### RETEMPN
* eat	Food and drink services
* hotel	Accommodation services
* ret_loc	Local retail
* ret_reg	Regional retail
### FPSEMPN
* fire	Finance, insurance and real estate services
* prof	Professional
### HEREMPN
* art_rec	Arts, recreation and entertainment services
* constr	Construction

* ed_high	Post-secondary education
* ed_k12	Elementary and secondary education
* ed_oth	Other education services

* gov	Public administration
* health	Health services

* info	Information services
* lease	Leasing services

* serv_bus	Business services
* serv_pers	Personal services
* serv_soc	Social services


* util	Utilities

* unclass	Unclassified employment
### OTHEMPN


* emp_total	Total Jobs

### Density Variables

* TotInt	Total Intersections
* DUDen	Dwelling Unit Density
* EmpDen	Employment Density
* PopDen	Population Density
* RetEmpDen	Retail Employment Density
* IntDenBin	Intersection Density Bin
* EmpDenBin	Employment Density Bin
* DuDenBin	Dwelling Unit Density Bin
* ACRES	MAZ Acres

