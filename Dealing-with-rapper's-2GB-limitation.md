Problem: csv2rdf4lod outputs Turtle and rapper cannot parse turtle files >2GB.

* this will not break batch processing with other datasets; it will just fail to contribute the big dataset's RDF.
* From data.gov/, `find */version/*/automatic -size +1900M` to find output files that rapper will fail to parse.
* $CSV2RDF4LOD_HOME/[bin/split_ttl.pl](https://github.com/timrdf/csv2rdf4lod-automation/blob/master/bin/split_ttl.pl)will take a list of files (do all in automatic/ at same time to avoid overwriting) and split them into `chunk-FILENAME-NNN.ttl`
* `du -sch *.raw.ttl | tail -1` will show file size of all raw ttl
* `du -sch chunk* | tail -1` will show file size of all chunked versions
* when everything is split, re-running dg-publish-raw.sh will pick up the chunks and fail silently on the unchunked.
* `stat -c "%s"` OR `stat -f "%z"`, depending on the flavor of unix...
* $CSV2RDF4LOD_HOME/[bin/util/bigttl2nt.sh](https://github.com/timrdf/csv2rdf4lod-automation/blob/master/bin/util/bigttl2nt.sh) will print nt to stdout.