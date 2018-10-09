simplified mandatory trip destination-choice model logsum
* calced for 12 HH cats based on income and autosufficiency for 2832 zones
* Logsum values are transformed from utils to typical weekday minutes of in-vehicle time by subtracting out the min value for each HH category
** Must transform to compare/combine values across categories
* Values for each HH category combined into a single metric, the Combined Mandatory Logsum (CML), by averaging each zone’s values using weights to represent each HH group’s regional share