This page describes how to configure and use [csv2rdf4lod-automation](https://github.com/timrdf/csv2rdf4lod-automation/wiki) to publish RDF conversion results using a Virtuoso triple store. 

I assume that the Virtuoso triple store is already installed. If not, check out the following links (just suggestions, I haven't _successfully_ installed it myself):

* <http://tw.rpi.edu/web/inside/endpoints/installing-virtuoso>
* <http://docs.openlinksw.com/virtuoso/fn_ttlp_mt.html>
* <http://docs.openlinksw.com/virtuoso/isql.html>

### Paths you need to know about a Virtuoso installation.

When someone says, "_Hey! I just finishing installing Virtuoso!_", ask them the locations of the following:

* `/opt/virtuoso/bin/isql` - the command line client to the Virtuoso database.
* `/opt/virtuoso/var/lib/virtuoso/db/virtuoso.ini` - the Configuration file for the OpenLink Virtuoso VDBMS Server. The two settings of interest are:
    * `ServerPort = 1111`
    * `DirsAllowed = `
* `/tmp/virtuoso-tmp/` - a directory to which Virtuoso has read access, so it can load files. This path appears to be a default because it is not listed in the `DirsAllowed` list of the `virtuoso.ini` (or is it just a `/tmp` thing?).
* `http://sparql.tw.rpi.edu/virtuoso/sparql` - the web-accessible SPARQL endpoint for the Virtuoso triplestore. When you (and csv2rdf4lod-automation) load something with `/opt/virtuoso/bin/isql`, the data is queryable from this URL.

### Misc bits you need to know about a Virtuoso installation.

* The UID (or is it PORT?)
* The password

### Paths you need to know about a csv2rdf4lod-automation installation.

* `/opt/csv2rdf4lod-automation/` - the directory created when installing; get it from: `echo $CSV2RDF4LOD_HOME`


misc:

`/opt/csv2rdf4lod-automation/tmp/virtuoso-tmp/`