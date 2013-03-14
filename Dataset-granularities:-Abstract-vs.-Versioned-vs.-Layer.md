When [csv2rdf4lod](https://github.com/timrdf/csv2rdf4lod-automation/wiki) converts tabular data to RDF, it also asserts metadata about the RDF using the [conversion](http://prefix.cc/conversion) vocabulary. In addition to grouping the triples that it produces into a [void](http://prefix.cc/void):Dataset, it organizes them according to three specific types of void:Dataset:

* conversion:AbstractDataset (subclass of void:Dataset)
* conversion:VersionedDataset (subclass of void:Dataset)
* conversion:LayerDataset (subclass of void:Dataset)

As described in [the naming phase](Conversion process phase: name), three provenance-related aspects are used to organize any third party data that are retrieved. Each aspect is given a short, URI-friendly identifier string:

* source identifier - indicates the person/agent/organization that provided the data. For example, "epa-gov" provides a variety of datasets.
* dataset identifier - indicates the logical group of data. For example, the EPA distinguishes between the datasets "photochemical-assessment-monitoring-stations-pams" and "historical-radnet-air-quality-data".
* version identifier - indicates the version of a particular dataset. For example, you could have retrieved version "r23" - a designation from EPA themselves, or I could have retrieved version "2013-Mar-14" because the EPA didn't provide a version designation for what they provided.

