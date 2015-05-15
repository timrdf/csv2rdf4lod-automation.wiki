[[Conversion process phase: publish]]

* The original need (done [here](https://github.com/timrdf/csv2rdf4lod-automation/blob/master/bin/cr-publish.sh#L118)) was to step into each conversion cockpit to invoke the extant publication trigger.
* A newer need (done [here](https://github.com/timrdf/csv2rdf4lod-automation/blob/master/bin/cr-publish.sh#L143)) is to handle custom publication triggers anywhere within the dataset abstraction hierarchy. e.g. https://github.com/tetherless-world/opendap/blob/master/data/source/us/opendap-prov/version/retrieve.sh#L77 for https://github.com/tetherless-world/opendap/wiki/OPeNDAP-Provenance
* The newest need was to publish the given files into htdocs and SPARQL endpoint -- a generalization of [aggregate-source-rdf.sh](https://github.com/timrdf/csv2rdf4lod-automation/blob/master/bin/aggregate-source-rdf.sh) for any file type instead of just RDF (they need to get linked into htdocs).

Predecessors to [cr-publish.sh](https://github.com/timrdf/csv2rdf4lod-automation/blob/master/bin/cr-publish.sh):
* `bin/`[convert-aggregate.sh](https://github.com/timrdf/csv2rdf4lod-automation/blob/master/bin/convert-aggregate.sh) was the original and is only used in the tabular conversion workflow.
* `bin/`[aggregate-source-rdf.sh](https://github.com/timrdf/csv2rdf4lod-automation/blob/master/bin/aggregate-source-rdf.sh) assumed *just* rdf input files. `bin/`[cr-publish-cockpit.sh](https://github.com/timrdf/csv2rdf4lod-automation/blob/master/bin/cr-publish-cockpit.sh) is a wrapper that digs into each conversion cockpit to invoke `aggregate-source-rdf.sh`.
* `bin/`[cr-ln-to-www-root.sh](https://github.com/timrdf/csv2rdf4lod-automation/blob/master/bin/cr-ln-to-www-root.sh) (See [[cr ln to www root.sh]] for more discussion)