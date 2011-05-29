This page describes how to configure and use [csv2rdf4lod-automation](https://github.com/timrdf/csv2rdf4lod-automation/wiki) to publish RDF conversion results using a Virtuoso triple store. 

I assume that the Virtuoso triple store is already installed. If not, check out the following links (just suggestions, I haven't _successfully_ installed it myself):

* <http://tw.rpi.edu/web/inside/endpoints/installing-virtuoso>
* <http://docs.openlinksw.com/virtuoso/fn_ttlp_mt.html>
* <http://docs.openlinksw.com/virtuoso/isql.html>

### Paths you need to know about a Virtuoso installation.

When someone says, "_Hey! I just finished installing Virtuoso!_", ask them the locations of the following:

* `/opt/virtuoso/` - the directory created when installing Virtuoso.
* `/opt/virtuoso/bin/isql` - the command line client to the Virtuoso database.
* `/opt/virtuoso/var/lib/virtuoso/db/virtuoso.ini` - the Configuration file for the OpenLink Virtuoso VDBMS Server. The two settings of interest are:
    * `ServerPort = 1111`
    * `DirsAllowed = `
* `/tmp/virtuoso-tmp/` - a directory to which Virtuoso has read access, so it can load files. This path appears to be a default because it is not listed in the `DirsAllowed` list of the `virtuoso.ini` (or is it just a `/tmp` thing?).
* `http://sparql.tw.rpi.edu/virtuoso/sparql` - the web-accessible SPARQL endpoint for the Virtuoso triplestore. When you (and csv2rdf4lod-automation) load something with `/opt/virtuoso/bin/isql`, the data is queryable from this URL.

### Misc bits you need to know about a Virtuoso installation.

* The port - often `1111`
* The username - often `dba`
* The password - often `dba`

### Paths you need to know about a csv2rdf4lod-automation installation.

* `/opt/csv2rdf4lod-automation/` - the directory created when installing; get it from: `echo $CSV2RDF4LOD_HOME`
* `/projects/twc-lobd/data/source/` - the directory holding the retrieved and converted data. This can be anywhere, but must be named `source/` and everything within it must follow the [directory naming conventions](https://github.com/timrdf/csv2rdf4lod-automation/wiki/Conversion-process-phase%3A-retrieve).

### Hook it all up.

Set the following environment variables in csv2rdf4lod-automation's `source-me.sh`:
```
export CSV2RDF4LOD_CONVERT_DATA_ROOT="/projects/twc-lobd/data/source"
export CSV2RDF4LOD_PUBLISH_VIRTUOSO="true"
export CSV2RDF4LOD_PUBLISH_VIRTUOSO_HOME="/opt/virtuoso"
export CSV2RDF4LOD_PUBLISH_VIRTUOSO_ISQL_PATH="/opt/virtuoso/bin/isql"
export CSV2RDF4LOD_PUBLISH_VIRTUOSO_PORT="1111"
export CSV2RDF4LOD_PUBLISH_VIRTUOSO_USERNAME="dba"
export CSV2RDF4LOD_PUBLISH_VIRTUOSO_PASSWORD="dba"
export CSV2RDF4LOD_PUBLISH_VIRTUOSO_SPARQL_ENDPOINT="http://sparql.tw.rpi.edu/virtuoso/sparql"
```

Give Virtuoso permission to read your converted data by editing `/opt/virtuoso/var/lib/virtuoso/db/virtuoso.ini`:

```
DirsAllowed = ... , /opt/csv2rdf4lod-automation/tmp, /projects/twc-lobd/data/source/
```

Next, fire up Virtuoso (as `root`):

```
root# virtuoso start
Starting OpenLink Virtuoso Open-Source Edition.
Server successfully started.

root# virtuoso status
Virtuoso server is running.
```
