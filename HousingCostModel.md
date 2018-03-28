This model combines UrbanSim data and external information to calculate the cost of housing experience by different household types. It assumes the following external components work:
* Explicit tenure
* True housing prices and rents
* Explicit representation of deed restricted units in basemap and forecast years

Households are assigned to four situations:
* Deed-restricted units: these households pay a set percentage of their income based on external data (around 27% of income, number from table). The count is determined by the number of HHs placed in deed-restricted units
* Subsidized rent: these households also pay a set percentage of their income (around 27%, number from table). There count is determined by a percentage of all households in the table (ie user defined)
*  



Table with 5 year market stuff
med/avg income for each quartile/segment