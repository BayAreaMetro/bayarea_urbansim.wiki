use _slr_ to start dataset, model etc names

* work in branch slr 
* identify table for parcel elevation in orca
     @orca.table()
        def slr_parcel_elevation():
        return po.read_csv(data/slr_parcel_elevation.csv index_col=parcel_id)
* identify table year inundation/floodier in orca
slr_progression.csv