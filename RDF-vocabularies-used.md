<center>csv2rdf4lod-automation is licensed under the [Apache License, Version 2.0](https://github.com/timrdf/csv2rdf4lod-automation/wiki/License)</center>

### purl twc conversion

* __prefix:__ `conversion`
* __namespace:__ <http://purl.org/twc/vocab/conversion/>
* __diagram:__ Not finished b/c ontology is not finished.
* __we use:__ all of it.
* __see:__ [[conversion:Enhancement]]

----

### [Vocabulary of Interlinked Datasets (VoID)](http://www.w3.org/TR/void/)

* __prefix:__ `void`
* __namespace:__
* __diagram:__ Not needed; their web page is awesome enough.
* __we use:__ `void:Dataset`, `void:subset`, `void:dataDump`, `void:vocabulary`, `void:exampleResource`
* __see:__ [[Dataset composition resulting from naming by source, dataset, and version]]
* __historical:__ <http://vocab.deri.ie/void>

----

### [VANN: A vocabulary for annotating vocabulary descriptions](http://vocab.org/vann/.html)

* __prefix:__ `vann`
* __namespace:__ <http://purl.org/vocab/vann/>
* __diagram:__ so simple, it doesn't need one. Check their web page.
* __we use:__ `vann:preferredNamespacePrefix` and `vann:preferredNamespaceUri` point to untyped literals.
* __see:__ [[Namespace prefix handling]]

----

### [Proof Markup Language](http://inference-web.org/wiki/Documentation)

* __prefix:__ `pmlp`, `pmlj`
* __namespace:__ <http://inference-web.org/2.0/pml-provenance.owl#> <http://inference-web.org/2.0/pml-justification.owl#>,
* __diagram:__ [pml-p](http://inference-web.org/w/images/b/b6/Pml-provenance.owl.owl.manual.graffle.pdf) [pml-j](http://inference-web.org/w/images/8/82/Pml-justification.owl.owl.manual.graffle.pdf)
* __we use:__ [a lot](http://logd.tw.rpi.edu/sparql?query-option=text&query=PREFIX+conversion%3A+%3Chttp%3A%2F%2Fpurl.org%2Ftwc%2Fvocab%2Fconversion%2F%3E%0D%0ASELECT+distinct+%3Fp%0D%0AWHERE+{%0D%0A++GRAPH+%3Chttp%3A%2F%2Flogd.tw.rpi.edu%2Fvocab%2FDataset%3E++{%0D%0A++++[]+%3Fp+[]%0D%0A++}%0D%0A++filter%28regex%28%3Fp%2C%27^http%3A%2F%2Finference-web.org%2F2.0.*%27%29%29%0D%0A}+order+by+%3Fp&service-uri=&output=html&callback=&tqx=&tp=)
* __see:__ [[Provenance]], <https://github.com/timrdf/plunk/wiki>

----

### [Dublin Core](http://dublincore.org/documents/dcmi-terms/)

* __prefix:__ `dcterms`
* __namespace:__ <http://purl.org/dc/terms/>
* __diagram:__ none; the web page is good enough.
* __we use:__ 
    * `dcterms:identifier` - [conversion output](A guided tour of csv2rdf4lod's Turtle dump file), [enhancement tailors' attribution](CSV2RDF4LOD_CONVERT_PERSON_URI)
    * `dcterms:creator` - __enhancement tailors' attribution__
    * `dcterms:contributor` - __enhancement tailors' attributio__
    * `dcterms:created` - __enhancement tailors' attribution__
    * `dcterms:modified` - __conversion output__, __enhancement tailors' attribution__
* __see:__ [[A guided tour of csv2rdf4lod's Turtle dump file]], [[CSV2RDF4LOD_CONVERT_PERSON_URI]]

----

### [Friend of a Friend (FOAF)](http://www.foaf-project.org/)

* __prefix:__ `foaf`
* __namespace:__ <http://xmlns.com/foaf/0.1/>
* __diagram:__ Done. IOU.
* __we use:__ `foaf:OnlineAccount`, `foaf:hasAccount`, `foaf:isPrimaryTopicOf`
* __see:__ [[CSV2RDF4LOD_CONVERT_PERSON_URI]], [[Distinction between a URI and a Web Page about it]]

----

### [The Statistical Core Vocabulary (scovo)](http://sw.joanneum.at/scovo/schema.html)

* __prefix:__ `scovo`
* __namespace:__ <http://purl.org/NET/scovo#>
* __diagram:__ 
* __we use:__ `scovo:Item` and "number of triples" on output dataset.
* __see:__ [[Converting with cell based subjects]], [[A guided tour of csv2rdf4lod's Turtle dump file]]

----

### [Semantically-Interlinked Online Communities (SIOC)](http://sioc-project.org/)

* __prefix:__ `sioc`
* __namespace:__ <http://rdfs.org/sioc/ns#>
* __diagram:__ 
* __we use:__ `sioc:account_of`
* __see:__ [[CSV2RDF4LOD_CONVERT_PERSON_URI]]

----

### [Vocabulary for multi-dimensional (e.g. statistical) data publishing](http://publishing-statistical-data.googlecode.com/svn/trunk/specs/src/main/html/cube.html)

* __prefixes:__ `qb`, `cube`
* __namespace:__ <http://purl.org/linked-data/cube#>
* [diagram](https://github.com/timrdf/csv2rdf4lod-automation/blob/master/doc/ontology-diagrams/cube-0.1.pdf?raw=true)
* __we use:__
* __see:__

----

### [NEPOMUK File Ontology](http://www.semanticdesktop.org/ontologies/nfo/)

* __prefix:__ `nfo`
* __we use:__ `nfo:FileHash`, `nfo:hasHash`, and `nfo:hashAlgorithm`.
* __see:__ [pcurl.sh](https://github.com/timrdf/csv2rdf4lod-automation/wiki/Script: pcurl.sh) 


----

### IRW

* __prefix:__ `irw`
* __namespace:__ <http://www.ontologydesignpatterns.org/ont/web/irw.owl#>
* __diagram:__ Mine is not good enough to publish.
* __we use:__ (e.g., <http://www.data.gov/download/1554/csv> `irw:redirectsTo` <http://gbk.eads.usaidallnet.gov/data/files/us_economic_assistance.csv>)
* __see:__ [pcurl.sh](https://github.com/timrdf/csv2rdf4lod-automation/wiki/Script: pcurl.sh) 

----

### [D2RQ](http://www4.wiwiss.fu-berlin.de/bizer/d2rq/)

* __prefix:__: `d2rq`
* __namespace:__ <http://www.wiwiss.fu-berlin.de/suhl/bizer/D2RQ/0.1#>
* __diagram:__ [here](https://github.com/timrdf/csv2rdf4lod-automation/blob/master/doc/ontology-diagrams/d2rq-0.1.pdf)
* __we use:__
* __see:__

### [SPARQL Service Description](http://www.w3.org/TR/2010/WD-sparql11-service-description-20100126/)
* __prefix:__: `sd`
* __namespace:__ <http://www.w3.org/ns/sparql-service-description#>
* __diagram:__ [here](https://github.com/timrdf/csv2rdf4lod-automation/raw/master/doc/ontology-diagrams/sparql-service-description-2010-10-31.pdf)
* __we use:__ `sd:Service`, `sd:url`, `sd:defaultDatasetDescription`, `sd:Dataset`, `sd:namedGraph`, `sd:NamedGraph`, `sd:name`
* __see:__

### Contact: Utility concepts for everyday life
* __prefix:__ `con`
* __namespace:__ <http://www.w3.org/2000/10/swap/pim/contact#>
* __diagram:__ feasible, but not cleaned up yet.
* __we use:__ `con:preferredURI`
* __see:__ [[conversion:domain_name]], [[conversion:domain_template]]

### Provenir

* __we use:__ `obo-ro:has_agent`, `provenir:agent`

### PML (oprov)

* __we use:__ `oprov:WasControlledBy`, `oprov:cause`, `oprov:effect`, `oprov:endTime`

### Hartig's Provenance Vocabulary

* __we use:__ `hartigprov:involvedActor`
* <http://sourceforge.net/apps/mediawiki/trdf/index.php?title=Provenance_Vocabulary>

### [[CoIN: Composition of Identifier Names]]

* __prefix:__ `coin`
* __namespace:__ <http://purl.org/court/def/2009/coin#>
* __diagram:__ [diagram](https://github.com/timrdf/csv2rdf4lod-automation/raw/master/doc/ontology-diagrams/coin-2010-10-06.pdf)
* __we use:__ `coin:slug`
* __see:__


### DOAP

* __prefix:__ `doap`
* __namespace:__ <http://usefulinc.com/ns/doap#>
* __diagram:__
* __we use:__ `doap:Version`, `doap:revision`, `doap:platform`, `doap:implements`, `doap:developer`, `doap:maintainer`, `doap:documenter`, `doap:helper`, `doap:homepage`, `doap:audience`, `doap:shortdesc`, `doap:description`, `doap:GitRepository`, `doap:browse`.

### dcat

(not used, yet?)

Notes:
* <http://www.w3.org/egov/wiki/Data_Catalog_Vocabulary/Vocabulary_Reference>
* Detail on [dcat:Catalog](http://vocab.deri.ie/dcat#Catalog)
* Superclass is [ds:Catalog](http://data.fundacionctic.org/vocab/catalog/datasets.html#Catalog)

### EARL

* <http://www.w3.org/ns/earl.rdf>
* see [[Script: cr test conversion.sh]]

### W3 test

* <http://www.w3.org/2006/03/test-description#>
* see [[Script: cr test conversion.sh]]

### Misc.

[LOD2's URI](http://data.lod2.eu/2011/tools/CSV2RDF4LOD) for csv2rdf4lod (was!) [vapour-approved](http://validator.linkeddata.org/vapour?vocabUri=http%3A%2F%2Fdata.lod2.eu%2F2011%2Ftools%2FCSV2RDF4LOD&classUri=http%3A%2F%2F&propertyUri=http%3A%2F%2F&instanceUri=http%3A%2F%2F&defaultResponse=dontmind&userAgent=vapour.sourceforge.net), while good ol' [data-gov.tw's](http://data-gov.tw.rpi.edu/wiki/Special:URIResolver/csv2rdf4lod) [chokes](http://validator.linkeddata.org/vapour?vocabUri=http%3A%2F%2Fdata-gov.tw.rpi.edu%2Fwiki%2FSpecial%3AURIResolver%2Fcsv2rdf4lod&classUri=http%3A%2F%2F&propertyUri=http%3A%2F%2F&instanceUri=http%3A%2F%2F&defaultResponse=dontmind&userAgent=vapour.sourceforge.net). So, we made [yet another](http://purl.org/twc/id/software/csv2rdf4lod).
