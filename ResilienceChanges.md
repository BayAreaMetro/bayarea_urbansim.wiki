#  Resilience Changes

We may represent the type of natural disasters in some scenarios: earthquakes, SLR/heightened flood regime, and 
wildfires. All of these will be run as segmented model runs: period up to the disaster, recovery period, post-recovery period. (We may be able to represent the recovery period as a dynamic set of changes that fade into the post-recovery period.)

For Earthquakes: A set of probabilities is entered at the zonal level (by default this would be by Census Tract--do we want to require pre-conversion to TAZ?). The probabilities reflect the likelihood that housing in given class within that zone is destroyed permanently or made temporarily uninhabitable. The classes will be existing structures vs post 2010 structures at a minimum but could include other attributes such as age, type, height, and a dummy indicating retrofit status (as determined by an external base year variable and/or the policy below). We want to remove destroyed buildings and displace their residents (and count both of these). We want to remove damaged structures from the market for 5 years, displace their residents, and perhaps increase their prices as they return to market (and count it all).


SLR
A freeform polygon represents the fire extent


Wildfires

Additions to UrbanSim:
* [Hazard Input Layer]
* 





* Rd hazus
* Probabilistic selection of structures
* Forced vacancy periods?
* Representing retrofits etc