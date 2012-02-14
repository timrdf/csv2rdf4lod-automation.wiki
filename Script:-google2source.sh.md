<center>csv2rdf4lod-automation is licensed under the [Apache License, Version 2.0](https://github.com/timrdf/csv2rdf4lod-automation/wiki/License)</center>

### Usage

Source location: $[CSV2RDF4LOD_HOME/bin/util/google2code.sh](https://github.com/timrdf/csv2rdf4lod-automation/blob/master/bin/util/google2source.sh)

```
$ google2source.sh 
usage: google2source.sh [-{w,f}] google-key local-name
    google-key - key from google spreadsheet URL
    local-name - local name within source/
```

### Correct Google sharing settings

The following settings need to be set to access the spreadsheet as a CSV via a URL request:

<img src="https://github.com/timrdf/csv2rdf4lod-automation/raw/master/doc/images/google2source-sharing-settings.png" alt="illustrating operations to set correct sharing settings"/>

### See

* [[Automated creation of a new Versioned Dataset]]
