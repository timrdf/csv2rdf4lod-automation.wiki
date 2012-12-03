<center>csv2rdf4lod-automation is licensed under the [Apache License, Version 2.0](https://github.com/timrdf/csv2rdf4lod-automation/wiki/License)</center>

If you invoked [csv2rdf4lod-automation](https://github.com/timrdf/csv2rdf4lod-automation/wiki) scripts withou the `CSV2RDF4LOD_` variables set, then their errors refer to this page.

The error looks like:

```
not set; source my-csv2rdf4lod-source-me.sh or see https://github.com/timrdf/csv2rdf.../CSV2RDF4LOD-not-set
```

### What to do

If you have [installed csv2rdf4lod-automation](Installing csv2rdf4lod automation), be sure that your current shell has sourced your [my-csv2rdf4lod-source-me.sh](https://github.com/timrdf/csv2rdf4lod-automation/wiki/Script:-source-me.sh). This sets the [shell environment variables](CSV2RDF4LOD environment variables) that the automation needs to find its scripts and control the automation process.


If you have not installed csv2rdf4lod-automation, try [[installing csv2rdf4lod automation]].

If you have any questions, feel free to email [me](http://tw.rpi.edu/instances/TimLebo).


### Scripts that lead to this page

`$CSV2RDF4LOD_HOME`[/bin/cr-create-convert-sh.sh](https://github.com/timrdf/csv2rdf4lod-automation/blob/master/bin/cr-create-convert-sh.sh) is one script that reports this.