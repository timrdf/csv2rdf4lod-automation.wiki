### conversion cockpit's doc/logs/*.txt

A log file is created every time the [[conversion trigger]] is pulled. It is placed in the [[conversion cockpit]]'s `doc/log/` directory.

`$CSV2RDF4LOD_HOME/bin/convert.sh` and `$CSV2RDF4LOD_HOME/bin/convert-aggregate.sh` always log messages to:

    CSV2RDF4LOD_LOG="doc/logs/csv2rdf4lod_log_e${eID}_`date +%Y-%m-%dT%H_%M_%S`.txt"

The number of logs in this directory is asserted as [[conversion:num_invocation_logs]] in the aggregated data dump Turtle file `publish/<dataset-id>-<version-id>.ttl`

### Loading and Deleting a graph.

These are in tmp b/c Virtuoso needs permission to write.

`$CSV2RDF4LOD_HOME`[/bin/util/virtuoso/vload](https://github.com/timrdf/csv2rdf4lod-automation/blob/master/bin/util/virtuoso/vload) stores logs to `$CSV2RDF4LOD_HOME/tmp/vload-tmp/input-files/*.log` with the latest at `$CSV2RDF4LOD_HOME/tmp/vload-tmp/input-files/latest.log`.

`$CSV2RDF4LOD_HOME`[/bin/util/virtuoso/vdelete](https://github.com/timrdf/csv2rdf4lod-automation/blob/master/bin/util/virtuoso/vdelete) stores logs to `$CSV2RDF4LOD_HOME/tmp/vdelete-tmp/*.log` with the latest at `$CSV2RDF4LOD_HOME/tmp/vdelete-tmp/latest.log`.

### populate-endpoint.sh

populate-endpoint.sh needs to be generalized beyond LOGD. It loads metadata from all conversions into a named graph and caches query results to static files to reduce endpoint load when supporting a web site.

`${CSV2RDF4LOD_HOME}/log/populate-endpoint.sh/*.log`

### Turning on the converter's logging

In debugging situations, I might have you turn this on. It should rarely be needed.

The Java implementation uses `java.util.logging` to log.

Turning logging on is parameterized by the [[CSV2RDF4LOD_CONVERT_DEBUG_LEVEL]] environment variable and takes affect within `$CSV2RDF4LOD_HOME/bin/convert.sh`:

    javaprops="-Djava.util.logging.config.file=$CSV2RDF4LOD_HOME/bin/logging/finest.properties"
    #javaprops=""

So,

```
$ export CSV2RDF4LOD_CONVERT_DEBUG_LEVEL=finer
```

other valid values include `fine`, `finer`, and `finest`.

`CSV2RDF4LOD_HOME/bin/logging/` contains `fine`, `finer`, and `finest.properties`.

(If you REALLY wanna get your hands dirty, add `your.properties` in `CSV2RDF4LOD_HOME/bin/logging/` and set your DEBUG_LEVEL to `your`.)