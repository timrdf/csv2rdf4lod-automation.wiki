### What's first?

* [[Generating enhancement parameters]]

### Introduction 

`csv2rdf4lod-automation` looks for the enhancement parameters within the `manual/` directory using the following convention:

* To determine the local name of the enhancement parameters, append `e1.params.ttl` to the local name of the CSV.
* Look for the enhancement parameters relative to the `manual/` directory.

So, for example, if the CSV is `source/my.csv`, the enhancement parameters will be at `manual/my.csv.e1.params.ttl`. Although the enhancement parameters are created automatically if they are absent during raw conversion, they are placed in `manual/` because they will be edited **by a human** (see [[Conversion process phase: retrieve]] for the distinction among `source/`, `manual/`, `automatic/`, and `publish/`).

There are two ways to apply enhancement parameters outside of the one `manual/*.e1.params.ttl` file that is used by default.

### Applying "Global" enhancement parameters

(Paths are relative to the "conversion cockpit"; see [[Directory Conventions]])

When attempting to convert `source/foo.csv`, `csv2rdf4lod-automation` looks for:

`manual/foo.csv.e1.params.ttl`

if not there, it looks for 

`../foo.csv.e1.params.ttl`

if not there, it looks for:

`../foo.csv.e1.params.ttl`


(for the actual implementation, see `$CSV2RDF4LOD_HOME/bin/convert.sh`)

### Using `conversion:includes`

[[conversion:includes]]