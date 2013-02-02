### Let's get to it!

`CSV2RDF4LOD_CONVERT_DATA_ROOT` is used in:

* bin/util/cr-load-endpoint-metadata.sh when [[Aggregating subsets of converted datasets]].
* bin/util/cr-load-endpoint-metadataset.sh when [[Aggregating subsets of converted datasets]].
* bin/util/virtuoso/vdelete - to create a log file in `source/$CSV2RDF4LOD_PUBLISH_OUR_SOURCE_ID/cr-vdelete/version/$versionID/doc/logs`.
* bin/util/virtuoso/vload - to see if Virtuoso can access the file that is to be loaded.


Discussed [in setup.sh](https://github.com/timrdf/csv2rdf4lod-automation/blob/master/bin/setup.sh#L161)

This variable is used when [[Publishing conversion results with a Virtuoso triplestore]], to avoid a redundant file copy.

### What is next?