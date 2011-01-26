`source/foo.csv`

looks for

`manual/foo.csv.e1.params.ttl`

if not there, looks for 

`../foo.csv.e1.params.ttl`

(for the actual implementation, see `$CSV2RDF4LOD_HOME/bin/convert.sh`)