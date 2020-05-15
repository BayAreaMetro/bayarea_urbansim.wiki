### Existing Planned Land Use

* **2020_03_04_zoning_parcels.csv** is stored on Box because of its size. This file links each parcel to its zoning_type_id. When this file is updated, update [datasources.py](https://github.com/BayAreaMetro/bayarea_urbansim/blob/0bb19066c9da84e8b1128f5ca36951eeebf844bf/baus/datasources.py#L288) in the [baus](https://github.com/yuqiww/bayarea_urbansim/tree/master/baus) folder.
* **zoning_lookup.csv** joins with the file above using id and provides the contraints for each zoning_type: maximum allowable intensity (max_far, max_dua, max_height) and allowed development type (14 two-letter dummy variables, [lookup file](https://github.com/BayAreaMetro/petrale/blob/master/incoming/dv_buildings_det_type_lu.csv)). When this file is updated, update [datasources.py](https://github.com/BayAreaMetro/bayarea_urbansim/blob/0bb19066c9da84e8b1128f5ca36951eeebf844bf/baus/datasources.py#L280).
### Scenario Planned Land Use
* When changing the field name of the planned land use designation (e.g. from 'zoningmodcat' in PBA40 to '**pba50zoningmodcat**' in PBA50, update [datasources.py](https://github.com/BayAreaMetro/bayarea_urbansim/blob/0bb19066c9da84e8b1128f5ca36951eeebf844bf/baus/datasources.py#L426) to source the new field.
* When adding new zoning scenarios, add the associated scenario-specific modfication table (e.g. [zoning_mods_4.csv](https://github.com/BayAreaMetro/bayarea_urbansim/blob/master/data/zoning_mods_4.csv) for Scenario 4) into the ['data'](https://github.com/BayAreaMetro/bayarea_urbansim/tree/master/data) folder, and insert a new column representing the new scenario into ['development_projects.csv'](https://github.com/BayAreaMetro/bayarea_urbansim/blob/master/data/development_projects.csv).
* Update scenario handlers to scenario-specific strategies in [policy.yaml, e.g. inclusionary zoning](https://github.com/BayAreaMetro/bayarea_urbansim/blob/4a477ebf2e18222742fef9653d1eb9f0b1b02dc8/configs/policy.yaml#L14).
* Add scenario-related geographies to model run summaries.  
* Also refer to [this page](https://github.com/BayAreaMetro/bayarea_urbansim/wiki/ScenarioComponents)
### Base Year GeoDatabase
* **03_04_2020_parcels_geography.csv**. When this file is updated, update [datasources.py](https://github.com/BayAreaMetro/bayarea_urbansim/blob/0bb19066c9da84e8b1128f5ca36951eeebf844bf/baus/datasources.py#L459).
* **2015_08_29_costar.csv** (to be added)
* **2018_05_23_parcel_to_maz22.csv** (to be added)
* **2018_10_17_parcel_to_taz1454sub.csv** (to be added)