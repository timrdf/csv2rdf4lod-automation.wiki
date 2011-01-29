### What's first?

[[Generating enhancement parameters]]

### Reusing

(Paths are relative to the "conversion cockpit"; see [[Directory Conventions]])

When attempting to convert `source/foo.csv`, `csv2rdf4lod-automation` looks for:

`manual/foo.csv.e1.params.ttl`

if not there, it looks for 

`../foo.csv.e1.params.ttl`

if not there, it looks for:

`../foo.csv.e1.params.ttl`


(for the actual implementation, see `$CSV2RDF4LOD_HOME/bin/convert.sh`)

