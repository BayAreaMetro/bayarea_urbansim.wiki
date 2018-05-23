MAZ-level variables are used as zone size terms etc in TM2. The new variables are bolded below. The table should be set up with a row for each MAZ and columns for each of these variables. The internal names are consistent and the table is produced for each forecast year. The divisions below are for clarity but shouldn't be in the table.
## MAZ and Demographic variables
* **MAZ**: integer, maz id from the parcel table
* **HH**: Total Households (including group quarters)
* **POP**: Total Population (including group quarters)

## Employment Variables
are built by summarizing the the empsix jobs in an MAZ and then proportioning them to the steelhead categories below using the region-level proportions in employment_controls.csv
* emp_total	Total Jobs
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
* util	Utilities
### RETEMPN
* eat	Food and drink services
* hotel	Accommodation services
* ret_loc	Local retail
* ret_reg	Regional retail
### FPSEMPN
* fire	Finance, insurance and real estate services
* lease	Leasing services
* prof	Professional
* serv_bus	Business services
### HEREMPN
* art_rec	Arts, recreation and entertainment services
* ed_high	Post-secondary education
* ed_k12	Elementary and secondary education
* ed_oth	Other education services
* health	Health services
* serv_pers	Personal services
* serv_soc	Social services
### OTHEMPN
* constr	Construction
* info	Information services
* gov	Public administration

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

