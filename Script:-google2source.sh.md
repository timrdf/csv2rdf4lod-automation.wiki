### Usage

Source location: $[CSV2RDF4LOD_HOME/bin/util/google2code.sh](https://github.com/timrdf/csv2rdf4lod-automation/blob/master/bin/util/google2source.sh)

```
$ google2source.sh 
usage: google2source.sh [-{w,f}] google-key local-name
    google-key - key from google spreadsheet URL
    local-name - local name within source/
```

### Wrapping ```google2source.sh`` to automatically create new versions of a dataset

Example:

```source/twc-rpi-edu/instance-hub-us-states-and-territories/version/2source.sh```:

```
#!/bin/bash

google2source.sh -w t9QH44S-_D6-4FQPOCM81BA auto
```