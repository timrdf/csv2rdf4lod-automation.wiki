[cr-droid.sh](https://github.com/timrdf/csv2rdf4lod-automation/blob/master/bin/util/cr-droid.sh) came out of the work at https://github.com/timrdf/prizms/wiki/PRONOM.

It is used within csv2rdf4lod by:

* bin/cr-create-versioned-dataset-dir.sh when it retrieves a file.
* bin/dataset/cr-aggregate-droid.sh runs cr-droid.sh for any retrievals that haven't had it done, so that it can aggregate them.