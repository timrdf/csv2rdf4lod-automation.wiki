`source-me.sh` has been renamed to `my-csv2rdf4lod-source-me.sh` to help make it clear that it sets up [csv2rdf4lod](https://github.com/timrdf/csv2rdf4lod-automation/wiki) **for your** system. `my-csv2rdf4lod-source-me.sh` should go under version control with the rest of your project, along with the [data root](csv2rdf4lod data root) and skeleton.


Created once (by [install.sh](https://github.com/timrdf/csv2rdf4lod-automation/blob/master/install.sh)) during installation, `my-csv2rdf4lod-source-me.sh` sets the [[CSV2RDF4LOD environment variables]] needed while running conversions. You need to `source` this script within each shell that you open, so it makes sense to add it to your `.profile`, `.bashrc`, or the like. See [[Installing csv2rdf4lod automation]].

The script [cr-vars.sh](https://github.com/timrdf/csv2rdf4lod-automation/wiki/Script: cr vars.sh) will list the values for each environment variable and provide an indication about how it will be treated (e.g., `not required`, or `will default to: false`).

For more advanced uses of the csv2rdf4lod-source-me.sh script in environments with many users, systems, and projects, see [CSV2RDF4LOD environment variables (considerations for a distributed workflow)](https://github.com/timrdf/csv2rdf4lod-automation/wiki/CSV2RDF4LOD-environment-variables-%28considerations-for-a-distributed-workflow%29).