`CSV2RDF4LOD_CONVERT_MACHINE_URI` and `CSV2RDF4LOD_CONVERT_PERSON_URI` are environment variables used to cite yourself for the work that do to produce high-quality data from a sea of chaotic ambiguity. To see the current values, use [cr-vars.sh](https://github.com/timrdf/csv2rdf4lod-automation/wiki/Script: cr-vars.sh). We recommend adding values to your [source-me.sh](https://github.com/timrdf/csv2rdf4lod-automation/wiki/Script: source-me.sh) as soon as you can after installation. To do that, just fill values into the variable declarations already provided:

    export CSV2RDF4LOD_CONVERT_MACHINE_URI=""
    ...
    export CSV2RDF4LOD_CONVERT_PERSON_URI=""