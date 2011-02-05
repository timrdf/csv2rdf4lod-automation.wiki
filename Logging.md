Two types of logging. The first one always happens, the second should rarely happen.

### doc/logs/.txt

`$CSV2RDF4LOD_HOME/bin/convert.sh` and `$CSV2RDF4LOD_HOME/bin/convert-aggregate.sh` always log messages to:

    CSV2RDF4LOD_LOG="doc/logs/csv2rdf4lod_log_e${eID}_`date +%Y-%m-%dT%H_%M_%S`.txt"

The number of logs in this directory is asserted as [[conversion:num_invocation_logs]] in the aggregated data dump Turtle file `publish/<dataset-id>-<version-id>.ttl`

### Turning on the converter's logging

In debugging situations, I might have you turn this on.

The Java implementation uses `java.util.logging` to log.

Turning logging on is not parameterized by an environment variable (yet?), but it can be turned on by toggling a comment in `$CSV2RDF4LOD_HOME/bin/convert.sh`:

    javaprops="-Djava.util.logging.config.file=$CSV2RDF4LOD_HOME/bin/logging/finest.properties"
    #javaprops=""

`CSV2RDF4LOD_HOME/bin/logging/` contains `fine`, `finer`, and `finest.properties`.