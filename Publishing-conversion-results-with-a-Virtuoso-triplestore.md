This page assumes that the Virtuoso triple store is already installed. If not, check out the following links:

* <http://tw.rpi.edu/web/inside/endpoints/installing-virtuoso>
* 

* `/opt/virtuoso/bin/isql` - the command line client to the Virtuoso database.
* `/opt/virtuoso/var/lib/virtuoso/db/virtuoso.ini` - the Configuration file for the OpenLink Virtuoso VDBMS Server. The two settings of interest are:
    * `ServerPort = 1111`
    * 'DirsAllowed = `
* `/tmp/virtuoso-tmp/` - a directory to Virutoso has read access for loading files. This path appears to be a default because it is not listed in the `DirsAllowed` list of the `virtuoso.ini`.