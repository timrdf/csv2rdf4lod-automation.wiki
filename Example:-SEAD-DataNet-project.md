2012-Aug-21:

* Jim emailed notification that `nced_repo_datasets_v4.xlsx` is available at http://sead.ncsa.illinois.edu. 
* Downgraded priority for [DROID dataset](http://sead.ncsa.illinois.edu/#dataset?id=tag:medici@uiuc.edu,2009:data_2-PMJ7szhg58dz9djCCOcg), focus is now exclusively on "nced_repo".
* @waiting Jim to hear from NCSA to let us know when the IDs for the 20 data sets are assigned and are available.
* created first cut of enhancement parameters in projects/sead/data/source/nced/metadata/version/2012-Aug-21-v4
* @waiting to find out how to post to mendici

2012-Aug-15:

Jim emailed three Excel files:

* nced_repo_datasets_v3.xlsx has data on first sheet (ignore the rest)
    * second sheet a list of draft terms we’ve been thinking of using
* NCED Projects and Associated People..xlsx
    * map from people names to URIs – was going to have to be a sparql query but the folks at Indiana created the spreadsheet.
* nced_droid_nozip_stats_v2.xlsx has data on first sheet (ignore the rest) (note: priority for this was downgraded)

2012-Aug-01:

Met with Jim, received printouts of two spreadsheets:

* NCED example instance data (dataset descriptions: { name: "3D Maps", contact_name : "Karen Campbell" ...})
* Draft mappings (e.g. "all_authors" : dcterms:creator )

Agreed to get access to http://sead.ncsa.illinois.edu to access:

* NCED DataSet Metadata spreadsheet and the 
* IRBO DROID directory/file analysis spreadsheet

2012-Jun-22:

When emailed four files, we want to nail down the source, dataset, and version numbers according to [[Conversion process phase: name]]. We'll use the date that we received the data files by email for the version identifier.

* complex_amoriflux.csv - `ornl-gov` / `ameriflux` / `2012-Jun-22`
    * based on "ARM USDA UNL OSU Woodward Switchgrass 1 California USA"
    * based on "Data Policy -- The AmeriFlux data provided on this site "
    * based on "File Origin - This file was created at Oak Ridge National Laboratory by the AmeriFlux and FLUXNET data management groups."
    * based on "Questions about these standardized files should be addressed to Tom Boden (bodenta@ornl.gov)."

* GHCN1.csv - `ncdc-noaa-gov` / `global-historical-climant-network-ghcn` / `2012-Jun-22`
    * based on google data value "GHCN - Global Historical Climate Network" to http://www.ncdc.noaa.gov/oa/climate/ghcn-daily/

* USGS_ODM.CSV - `usgs-gov` / `odm` / `2012-Jun-22`
    * based on file name and google search.

* USGS_raw.xlsx

