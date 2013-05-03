### What is first

* [[One click data dump]] makes it easy to get all RDF from a Prizms node.
* [util/p-and-c.sh](https://github.com/timrdf/csv2rdf4lod-automation/blob/master/bin/util/p-and-c.sh) lists all properties and classes used in an RDF file.
* [Linked Open Vocabularies](http://lov.okfn.org/dataset/lov/) and [prefix.cc](http://prefix.cc) maintain collections of vocabulary namespaces.
* VoID can be used to describe [which vocabularies a dataset uses](http://www.w3.org/TR/2011/NOTE-void-20110303/#vocabularies).

### What we will cover

* How csv2rdf4lod asserts `void:vocabulary` during conversion.
* How csv2rdf4lod-automation discovers `void:vocabulary` after conversion
    * ... thanks to [Linked Open Vocabularies](http://lov.okfn.org/dataset/lov/).
    * ... thanks to [prefix.cc](http://prefix.cc).

### Let's get to it

#### csv2rdf4lod during conversion

Every time the Java implementation of csv2rdf4lod asserts a triple, it also asserts the property and class that it asserted. The class `edu.rpi.tw.data.csv.valuehandlers.DefaultValueHandler` maintains `Set<URI>`s `assertedPredicates` and `assertedClasses`. Example [Sesame](http://www.openrdf.org/) code looks like:

```
repositoryConnection.add(valueR, additionalPredicate, templateFiller.tryExpand(additionalObject));
super.assertedPredicates.add(additionalPredicate);
if( additionalPredicate.equals(RDF.TYPE) ) {
	super.assertedClasses.add((URI)templateFiller.tryExpand(additionalObject));
}
```

The Java instrumenation above results in the metadata in `automatic/*.void.ttl`:

```
<http://lofd.tw.rpi.edu/source/datahub-io/dataset/corpwatch/version/2013-Apr-24/conversion/enhancement/1> 
   a void:Dataset;
   conversion:uses_predicate void:inDataset , ov:csvRow , 
      ov:subjectDiscriminator , dcterms:isReferencedBy , e1:no_sic , 
      rdfs:label , e1:most_recent , e1:year , corpwatch_vocab:company_name , 
      dcterms:title , e1:source_type , foaf:page , e1:top_parent_id , e1:min_year , 
      e1:num_children , dcterms:isPartOf , skos:broader , con:preferredURI , 
      e1:max_year , dcterms:identifier , e1:num_parents , prov:alternateOf , 
      datahub-io_vocab:bestLocation ;

   void:vocabulary <http://rdfs.org/ns/void#> , 
      <http://open.vocab.org/terms/> , <http://purl.org/dc/terms/> , 
      <http://lofd.tw.rpi.edu/source/datahub-io/dataset/corpwatch/vocab/enhancement/1/> , 
      <http://www.w3.org/2000/01/rdf-schema#> , 
      <http://lofd.tw.rpi.edu/source/datahub-io/dataset/corpwatch/vocab/> , 
      <http://xmlns.com/foaf/0.1/> , <http://www.w3.org/2004/02/skos/core#> , 
      <http://www.w3.org/2000/10/swap/pim/contact#> , 
      <http://www.w3.org/ns/prov#> , 
      <http://lofd.tw.rpi.edu/source/datahub-io/vocab/> .
```


#### csv2rdf4lod-automation after conversion (via LOV)

LOV updates http://lov.okfn.org/dataset/lov/lov.rdf daily. We can get the vocabulary namespaces by applying the [query](https://github.com/timrdf/lodcloud/blob/master/data/source/lov-okfn-org/lov/src/preferredNamespaceUri.rq):

```
prefix vann: <http://purl.org/vocab/vann/>
prefix voaf: <http://purl.org/vocommons/voaf#>

select distinct ?namespace
where {
   ?vocab 
      a voaf:Vocabulary;
      vann:preferredNamespaceUri ?namespace
   .   
}
```


`tdbquery --loc=manual/lov.rdf.tdb --query=../../src/preferredNamespaceUri.rq --results csv | grep -v "^namespace" | sort -u` produces:

```
http://aims.fao.org/aos/geopolitical.owl#
http://cms-wg.sti2.org/ns/minimal-service-model#
http://commontag.org/ns#
http://contextus.net/ontology/ontomedia/core/expression#
http://contextus.net/ontology/ontomedia/ext/common/trait#
http://courseware.rkbexplorer.com/ontologies/courseware#
http://creativecommons.org/ns#
http://d-nb.info/standards/elementset/agrelon.owl#
http://d-nb.info/standards/elementset/gnd#
http://data.archiveshub.ac.uk/def/
http://data.lirmm.fr/ontologies/food#
...
```

#### csv2rdf4lod-automation after conversion (via prefix.cc)

prefix.cc provides its prefix mappings as [RDF](http://prefix.cc/popular/all.file.vann) and [CSV](http://prefix.cc/popular/all.file.csv).

### What is next

* [[Finding Linksets among Linked Data Bubbles]]