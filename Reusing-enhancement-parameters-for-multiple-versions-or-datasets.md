When attempting to convert `source/foo.csv`, the `csv2rdf4lod-automation` looks for [my text][myfootnote]:

`manual/foo.csv.e1.params.ttl`

if not there, it looks for 

`../foo.csv.e1.params.ttl`

(for the actual implementation, see `$CSV2RDF4LOD_HOME/bin/convert.sh`)

[myfootnote]: paths are relative to the "conversion cockpit"; see [[Directory Conventions]]