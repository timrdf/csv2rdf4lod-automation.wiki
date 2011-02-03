From your "conversion cockpit" (e.g. csv2rdf4lod/data/source/data-gov/401/version/1st-anniversary):

    cat `manual/budauth.csv.e1.params.ttl` | awk -f `$CSV2RDF4LOD_HOME/bin/util/cell-ify-eparams.awk`