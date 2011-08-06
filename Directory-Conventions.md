See [[Conversion process phase: retrieve]].

The shell scripts in [csv2rdf4lod-automation](https://github.com/timrdf/csv2rdf4lod-automation/wiki) require a directory structure corresponding to the **source**, **dataset**, and **version** identifiers of the dataset being created, so that the original data sources and the conversion results are consistently organized. 

Directory creation is discussed in [[Conversion process phase: retrieve]].

Note that the shell scripts provided in csv2rdf4lod-automation are not required to use [csv2rdf4lod.jar](https://github.com/timrdf/csv2rdf4lod-automation/blob/master/bin/dup/csv2rdf4lod.jar). So if you don't like these directory conventions and want to start from scratch to [name](https://github.com/timrdf/csv2rdf4lod-automation/wiki/Conversion-process-phase:-name), [retrieve](https://github.com/timrdf/csv2rdf4lod-automation/wiki/Conversion-process-phase:-retrieve), [tweak](https://github.com/timrdf/csv2rdf4lod-automation/wiki/Conversion-process-phase:-tweak-enhancement-parameters), [convert](https://github.com/timrdf/csv2rdf4lod-automation/wiki/Conversion-process-phase:-pull-conversion-trigger), and [publish](https://github.com/timrdf/csv2rdf4lod-automation/wiki/Conversion-process-phase:-publish) everything that revolves around invoking the jar, feel free!

See [[Conversion process phase: retrieve]].

### Adding custom retrieval code to the directory structure

Unfortunately, many data providers do not make it straightforward to obtain their data, rendering a direct URL request inadequate.

If our source identifier, dataset identifier, and version identifier were `SSS`, `DDD`, and `VVV`, respectively, the directory structure becomes:

```
what-you-want/source/SSS/DDD/version/VVV/source/their.csv
what-you-want/source/SSS/DDD/version/VVV/source/their.csv.pml.ttl
```

If it took more than a URL request to get `their.csv`, some custom code might be required. In this case, we recommend setting up shop at:

```
what-you-want/source/SSS/DDD/src/
what-you-want/source/SSS/DDD/bin/
```

Then, when using `DDD/version/2source.sh` (see [[Automated creation of a new Versioned Dataset]]) to automatically obtain the source organization's data, it invokes stuff in `DDD/bin` or `DDD/src` to invoke the super special scrapers that needed to be cobbled together.

### A little help

Run `$CSV2RDF4LOD_HOME`[/bin/cr-pwd-type.sh](https://github.com/timrdf/csv2rdf4lod-automation/blob/master/bin/cr-pwd-type.sh) and it will tell you what type of directory you are in.

```
/mnt/raid/data-gov/svn/logd-csv2rdf4lod/data/source/worldbank-org/world-development-indicators/version/2011-Jul-29$ cr-pwd-type.sh 
cr:conversion-cockpit
/mnt/raid/data-gov/svn/logd-csv2rdf4lod/data/source/worldbank-org/world-development-indicators/version/2011-Jul-29$ cd ..
/mnt/raid/data-gov/svn/logd-csv2rdf4lod/data/source/worldbank-org/world-development-indicators/version$ cr-pwd-type.sh 
cr:directory-of-versions
/mnt/raid/data-gov/svn/logd-csv2rdf4lod/data/source/worldbank-org/world-development-indicators/version$ cd ..
lebot@gemini:/mnt/raid/data-gov/svn/logd-csv2rdf4lod/data/source/worldbank-org/world-development-indicators$ cr-pwd-type.sh 
cr:dataset
/mnt/raid/data-gov/svn/logd-csv2rdf4lod/data/source/worldbank-org/world-development-indicators$ cd ..
/mnt/raid/data-gov/svn/logd-csv2rdf4lod/data/source/worldbank-org$ cr-pwd-type.sh 
cr:source
/mnt/raid/data-gov/svn/logd-csv2rdf4lod/data/source/worldbank-org$ cd ..
/mnt/raid/data-gov/svn/logd-csv2rdf4lod/data/source$ cr-pwd-type.sh 
cr:data-root
/mnt/raid/data-gov/svn/logd-csv2rdf4lod/data/source$ cd ..
/mnt/raid/data-gov/svn/logd-csv2rdf4lod/data$ cr-pwd-type.sh 
Not recognized; see https://github.com/timrdf/csv2rdf4lod-automation/wiki/Directory-Conventions
```


Run `$CSV2RDF4LOD_HOME`[/bin/cr-pwd-type.sh](https://github.com/timrdf/csv2rdf4lod-automation/blob/master/bin/util/is-pwd-a.sh) returns *yes* or *no* for the a given directory type and lists the types with `--types`.