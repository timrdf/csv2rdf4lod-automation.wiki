### What is first

* [Vocabulary of Interlinked Datasets (VoID)](http://www.w3.org/TR/void/) is an RDF vocabulary to describe sets of RDF graphs -- including where to download them.
* We use the [[Aggregating subsets of converted datasets]] pattern to produce the "one click data dump" within csv2rdf4lod-automation.

### What we will cover


### Let's get to it!

[add-metadata.py](https://github.com/timrdf/DataFAQs/blob/master/services/sadi/ckan/add-metadata.py) is a [FAqT Service](https://github.com/timrdf/DataFAQs/wiki/FAqT-Service) (and thus, a [SADI](https://github.com/timrdf/DataFAQs/wiki/SADI-Semantic-Web-Services-framework) service) that accepts a proper RDF description of a LOD Cloud bubble and updates the CKAN entry on http://datahub.io. The file [data/source/healthdata-tw-rpi-edu/cr-datahub-lodcloud/version/twc-healthdata.ttl](https://github.com/jimmccusker/twc-healthdata/blob/master/data/source/healthdata-tw-rpi-edu/cr-datahub-lodcloud/version/twc-healthdata.ttl) provides the initial description of twc-healthdata as a Linked Data source.

[cr-full-dump.sh](https://github.com/timrdf/csv2rdf4lod-automation/blob/master/bin/util/cr-full-dump.sh) gathers all versioned dataset dump files into a single gzipped ntriples file that contains all RDF data in a csv2rdf4lod node. The URL of the "one-click data download" can (will) be found in the VoID description of the csv2rdf4lod node (e.g. http://healthdata.tw.rpi.edu/void.ttl). (TODO: the file is created from [cron](https://github.com/jimmccusker/twc-healthdata/blob/master/data/source/healthdata-tw-rpi-edu/cr-cron/version/cron.sh), but it isn't published and isn't mentioned in the void file yet).

[nt-nodes.sh](https://github.com/timrdf/csv2rdf4lod-automation/blob/master/bin/util/nt-nodes.sh) takes a RDF file and produces a list URI nodes in the graph.

### What is next

* [twc-healthdata example](https://github.com/jimmccusker/twc-healthdata/wiki/Listing-twc-healthdata-as-a-LOD-Cloud-Bubble)