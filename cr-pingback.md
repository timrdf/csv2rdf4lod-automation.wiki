### What is first

* It's useful to report [[Finding Linksets among Linked Data Bubbles]] back to datahub.io.
* cr pingback requires [CSV2RDF4LOD_PUBLISH_DATAHUB_METADATA_OUR_BUBBLE_ID](CSV2RDF4LOD environment variables) to know what datahub.io dataset to update.
* cr-pingback gets hung up by https://github.com/timrdf/DataFAQs/issues/125, it's currently a manual one-time fix.

### What we will cover

This page describes how [cr-pingback.sh](https://github.com/timrdf/csv2rdf4lod-automation/blob/master/bin/cr-pingback.sh) dereferences a Prizms node's `/void` and submits it to its datahub.io listing using DataFAQs' add-metadata.py.

### Let's get to it!

[add-metadata.py](https://github.com/timrdf/DataFAQs/blob/master/services/sadi/ckan/add-metadata.py) only processes instances of [datafaqs](http://prefix.cc/datafaqs):CKANDataset. `/void` is typed to datafaqs:CKANDataset as part of the processing in the following two places. So, one of them must occur before datahub.io will be updated.

* [bin/secondary/cr-linksets.sh](https://github.com/timrdf/csv2rdf4lod-automation/tree/master/bin/secondary/cr-linksets.sh) is [enabled as a secondary derived dataset](https://github.com/timrdf/csv2rdf4lod-automation/wiki/Secondary-Derivative-Datasets#cr-linksets) and asserts:
    * [owl:sameAs datahub.io; a datafaqs:CKANDataset; void:subset linkset](https://github.com/timrdf/csv2rdf4lod-automation/tree/master/bin/secondary/cr-linksets.sh#L179)
    * [void:vocabulary](https://github.com/timrdf/csv2rdf4lod-automation/blob/master/bin/secondary/cr-linksets.sh#L223)
    * [cr-dataset-uri.sh](https://github.com/timrdf/csv2rdf4lod-automation/blob/master/bin/cr-dataset-uri.sh) argument [--abstract](https://github.com/timrdf/csv2rdf4lod-automation/blob/master/bin/secondary/cr-linksets.sh#L176)
* [bin/util/cr-full-dump.sh](https://github.com/timrdf/csv2rdf4lod-automation/blob/master/bin/util/cr-full-dump.sh#L226) asserts:
    * [a void:Dataset, dcat:Dataset; void:rootResource; void:dataDump; dcat:distribution...](https://github.com/timrdf/csv2rdf4lod-automation/blob/master/bin/util/cr-full-dump.sh#L196)
    * [a datafaqs:CKANDataset; owl:sameAs datahub](https://github.com/timrdf/csv2rdf4lod-automation/blob/master/bin/util/cr-full-dump.sh#L227)
    * [a doap:Project with doap:repository](https://github.com/timrdf/csv2rdf4lod-automation/blob/master/bin/util/cr-full-dump.sh#L256)
    * [void:exampleResource](https://github.com/timrdf/csv2rdf4lod-automation/blob/master/bin/util/cr-full-dump.sh#L295)
    * [void:triples and dcterms:date](https://github.com/timrdf/csv2rdf4lod-automation/blob/master/bin/util/cr-full-dump.sh#L305)


add-metadata.py [only processes instances of datafaqs:CKANDataset](https://github.com/timrdf/DataFAQs/blob/master/services/sadi/ckan/add-metadata.py#L83), which isn't asserted until [cr-full-dump.sh](https://github.com/timrdf/csv2rdf4lod-automation/blob/master/bin/util/cr-full-dump.sh#L228) has a pass.

[cr-dataset-uri.sh](https://github.com/timrdf/csv2rdf4lod-automation/blob/master/bin/cr-dataset-uri.sh) asserts `<$CSV2RDF4LOD_BASE_URI/void> a void:Dataset;`, so anything that publishes its response into the triple store will get `/void` to return *some* RDF description.

### What is next