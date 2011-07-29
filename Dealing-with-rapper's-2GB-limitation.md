Problem: csv2rdf4lod outputs Turtle and rapper cannot parse turtle files >2GB.

### Recognizing that the file is too big.

* `find */version/*/automatic -size +1900M` to find output files that rapper will fail to parse.
* `stat -c "%s"` OR `stat -f "%z"`, depending on the flavor of unix...
* `du -sch *.ttl | tail -1` will show file size

### Dealing with a too-big file.

* $CSV2RDF4LOD_HOME/[bin/split_ttl.pl](https://github.com/timrdf/csv2rdf4lod-automation/blob/master/bin/split_ttl.pl) will take a list of files (do all in automatic/ at same time to avoid overwriting) and split them into `chunk-FILENAME-NNN.ttl`

* $CSV2RDF4LOD_HOME/[bin/util/bigttl2nt.sh](https://github.com/timrdf/csv2rdf4lod-automation/blob/master/bin/util/bigttl2nt.sh) will print nt to stdout.