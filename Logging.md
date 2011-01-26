### doc/log

### Turning on the converter's logging

The Java implementation uses `java.util.logging` to log.

Turning logging on is not parameterized by an environment variable (yet?), but it can be turned on by toggling a comment in `$CSV2RDF4LOD_HOME/bin/convert.sh`:

    javaprops="-Djava.util.logging.config.file=$CSV2RDF4LOD_HOME/bin/logging/finest.properties"
    #javaprops=""

`CSV2RDF4LOD_HOME/bin/logging/` contains `fine`, `finer`, and `finest.properties`.