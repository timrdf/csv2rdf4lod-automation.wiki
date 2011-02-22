See [[conversion:Enhancement]].

### Example

<img src="https://github.com/timrdf/csv2rdf4lod-automation/raw/master/doc/images/csv2rdf4lod-lod-linking.png" alt="diagram showing two datasets lod-linked to the same entity" width="60%"/>

What datasets mention Maine ([results](http://logd.tw.rpi.edu/sparql?query-option=text&query=PREFIX+conversion%3A+%3Chttp%3A%2F%2Fpurl.org%2Ftwc%2Fvocab%2Fconversion%2F%3E%0D%0ASELECT+%3Fg+%3Fmaine%0D%0AWHERE+{%0D%0A++GRAPH+%3Fg++{%0D%0A++++%3Fmaine+owl%3AsameAs+%3Chttp%3A%2F%2Fdbpedia.org%2Fresource%2FMaine%3E%0D%0A++}%0D%0A++filter%28%3Fg+!%3D+conversion%3ASameAsDataset%29%0D%0A}order+by+%3Fg+%3Fmaine&service-uri=&output=html&callback=&tqx=&tp=))?

```
PREFIX conversion: <http://purl.org/twc/vocab/conversion/>
SELECT ?g ?maine
WHERE {
  GRAPH ?g  {
    ?maine owl:sameAs <http://dbpedia.org/resource/Maine>
  }
  filter(?g != conversion:SameAsDataset)
}order by ?g ?maine
```

### Introduction

Objects that are [promoted to Resources](conversion:range rdfs:Resource) may be linked to external resources. A list of RDF files containing mappings and a list of predicates to query those mappings may be specified (with __conversion:links_via__ and [[conversion:subject_of]], respectively). All predicates listed by `conversion:subject_of` will be used in all files listed by `conversion:links_via`. To express more granular control, use multiple ObjectSameAsEnhancements listing different files and predicates.

### Relationship to `owl:InverseFunctionalProperty`
__convesion:links_via__ cites lod-link files that should be used to perform locally scoped `owl:InverseFunctionalProperty` or `owl:FunctionalProperty` reasoning to derive an `owl:sameAs` for the subject or object of a triple created during conversion.

### Writing the enhancement parameters

e.g. [data-gov's 1147 dataset](http://logd.tw.rpi.edu/source/data-gov/dataset/1147/version/2009-Oct-07)

[countyoutflow0708.csv.e1.params.ttl](http://logd.tw.rpi.edu/source/data-gov/provenance_file/1147/version/2009-Oct-07/manual/countyoutflow0708.csv.e1.params.ttl):

```
@prefix dcterms: <http://purl.org/dc/terms/> .
@prefix :        <http://logd.tw.rpi.edu/source/data-gov/dataset/1147/params/enhancement/1/> .
 
:dataset a void:Dataset;
 
   conv:base_uri           "http://logd.tw.rpi.edu"^^xsd:anyURI;
   conv:source_identifier  "data-gov";
   conv:dataset_identifier "1147";
   conv:dataset_version    "2009-Oct-08";
   conv:conversion_process [
      a conv:RawConversionProcess;
      conv:enhancement_identifier "1";
      conv:enhance [
         ov:csvCol           1;
         ov:csvHeader       "State_Code_Origin";
         conv:property_name "state_code_origin";
         conv:range          rdfs:Resource;
         <font color="#FF0000">a conv:TypedResourcePromotionEnhancement;
         conv:range_name    "state";
 
         a conv:ObjectSameAsEnhancement;
         conv:links_via <http://www.rpi.edu/~lebot/lod-links/state-fips-dbpedia.ttl>,
                        <http://www.rpi.edu/~lebot/lod-links/state-fips-geonames.ttl>,
                        <http://www.rpi.edu/~lebot/lod-links/state-fips-govtrack.ttl>;
         conv:subject_of dcterms:identifier;</font>
      ];
   ];
.
```

The lod-link files [state-fips-dbpedia.ttl](http://www.rpi.edu/~lebot/lod-links/state-fips-dbpedia.ttl), [state-fips-geonames.ttl](http://www.rpi.edu/~lebot/lod-links/state-fips-geonames.ttl), [state-fips-govtrack.ttl](http://www.rpi.edu/~lebot/lod-links/state-fips-govtrack.ttl):

```
@prefix dcterms: <http://purl.org/dc/terms/> .
 
state-fips-dbpedia.ttl:
 <http://dbpedia.org/resource/Alabama> dc:identifier "AL", "01", "Alabama", "ALABAMA", "alabama" .
state-fips-geonames.ttl:
 <http://sws.geonames.org/4829764/> dc:identifier "AL", "01", "Alabama", "ALABAMA", "alabama" .
state-fips-govtrack.ttl
 <http://www.rdfabout.com/rdf/usgov/geo/us/AL> dc:identifier "01", "AL", "Alabama", "ALABAMA", "alabama" .
```

And [input](http://logd.tw.rpi.edu/source/data-gov/file/1147/version/2009-Oct-07/conversion/data-gov-1147-2009-Oct-07.raw.ttl.tgz):

```
 @prefix ds1147: <http://logd.tw.rpi.edu/source/data-gov/dataset/1147/version/2009-Oct-08/> .
 
 ds1147:thing_1 raw:state_code_origin  "01".
```
 
__becomes__ ([e1](http://logd.tw.rpi.edu/source/data-gov/file/1147/version/2009-Oct-07/conversion/data-gov-1147-2009-Oct-07.e1.ttl.tgz))

``` 
@prefix e1: <http://logd.tw.rpi.edu/source/data-gov/dataset/1147/vocab/enhancement/1/> .
 
ds1147:thing_1  e1:state_code_origin <http://logd.tw.rpi.edu/source/data-gov/dataset/1147/type/state/01> .
 
<http://logd.tw.rpi.edu/source/data-gov/dataset/1147/type/state/01>
   rdfs:label "01";
   owl:sameAs <http://dbpedia.org/resource/Alabama>, 
              <http://sws.geonames.org/4829764/>, 
              <http://www.rdfabout.com/rdf/usgov/geo/us/AL>;
.
```

### Queries

What predicates point to something that is owl:sameAs something else ([results](http://logd.tw.rpi.edu/sparql?query-option=text&query=PREFIX+owl%3A++++++++%3Chttp%3A%2F%2Fwww.w3.org%2F2002%2F07%2Fowl%23%3E%0D%0APREFIX+dcterms%3A++++%3Chttp%3A%2F%2Fpurl.org%2Fdc%2Fterms%2F%3E%0D%0APREFIX+conversion%3A+%3Chttp%3A%2F%2Fpurl.org%2Ftwc%2Fvocab%2Fconversion%2F%3E%0D%0APREFIX+ov%3A+++++++++%3Chttp%3A%2F%2Fopen.vocab.org%2Fterms%2F%3E%0D%0APREFIX+e1%3A+++++++++%3Chttp%3A%2F%2Flogd.tw.rpi.edu%2Fsource%2Fepa-gov-mcmahon-ethan%2Fdataset%2Fenvironmental-reports%2Fvocab%2Fenhancement%2F1%2F%3E%0D%0A%0D%0ASELECT+distinct+%3Fp%0D%0AWHERE+{%0D%0A++GRAPH+%3Chttp%3A%2F%2Flogd.tw.rpi.edu%2Fsource%2Fepa-gov-mcmahon-ethan%2Fdataset%2Fenvironmental-reports%2Fversion%2F2011-Jan-12%3E++{%0D%0A++++%3Fs+%3Fp+%3Ft+.%0D%0A++++%3Ft+owl%3AsameAs+%3Fo+.%0D%0A++++optional+{+%3Fo+dcterms%3AisReferencedBy+%3Fb+}+filter%28!bound%28%3Fb%29%29%0D%0A++}%0D%0A}&service-uri=&output=html&callback=&tqx=&tp=))?

```
PREFIX owl:        <http://www.w3.org/2002/07/owl#>
PREFIX dcterms:    <http://purl.org/dc/terms/>
PREFIX conversion: <http://purl.org/twc/vocab/conversion/>
PREFIX ov:         <http://open.vocab.org/terms/>
PREFIX e1:         <http://logd.tw.rpi.edu/source/epa-gov-mcmahon-ethan/dataset/environmental-reports/vocab/enhancement/1/>

SELECT distinct ?p
WHERE {
  GRAPH <http://logd.tw.rpi.edu/source/epa-gov-mcmahon-ethan/dataset/environmental-reports/version/2011-Jan-12>  {
    ?s ?p ?t .
    ?t owl:sameAs ?o .
    optional { ?o dcterms:isReferencedBy ?b } filter(!bound(?b))
  }
}
```

Quality Assurance: For a predicate that we expect to point to a lod-linked resource, which objects did not link ([results](http://logd.tw.rpi.edu/sparql?query-option=text&query=PREFIX+owl%3A++++++++%3Chttp%3A%2F%2Fwww.w3.org%2F2002%2F07%2Fowl%23%3E%0D%0APREFIX+dcterms%3A++++%3Chttp%3A%2F%2Fpurl.org%2Fdc%2Fterms%2F%3E%0D%0APREFIX+conversion%3A+%3Chttp%3A%2F%2Fpurl.org%2Ftwc%2Fvocab%2Fconversion%2F%3E%0D%0APREFIX+ov%3A+++++++++%3Chttp%3A%2F%2Fopen.vocab.org%2Fterms%2F%3E%0D%0APREFIX+roe%3A++++++++%3Chttp%3A%2F%2Flogd.tw.rpi.edu%2Fsource%2Fepa-gov-mcmahon-ethan%2Fdataset%2Fenvironmental-reports%2Fvocab%2F%3E%0D%0APREFIX+e1%3A+++++++++%3Chttp%3A%2F%2Flogd.tw.rpi.edu%2Fsource%2Fepa-gov-mcmahon-ethan%2Fdataset%2Fenvironmental-reports%2Fvocab%2Fenhancement%2F1%2F%3E%0D%0A%0D%0ASELECT+distinct+%3Ftaxon+%3Fid%0D%0AWHERE+{%0D%0A++GRAPH+%3Chttp%3A%2F%2Flogd.tw.rpi.edu%2Fsource%2Fepa-gov-mcmahon-ethan%2Fdataset%2Fenvironmental-reports%2Fversion%2F2011-Jan-12%3E++{%0D%0A++++[]+roe%3Aepa_web_taxonomy_term+%3Ftaxon+.%0D%0A++++optional+{+%3Ftaxon+dcterms%3Aidentifier+%3Fid+}%0D%0A++++optional+{+%3Ftaxon+owl%3AsameAs+%3Fo+}+filter%28!bound%28%3Fo%29%29%0D%0A++}%0D%0A}&service-uri=&output=html&callback=&tqx=&tp=))?

```sparql
PREFIX owl:        <http://www.w3.org/2002/07/owl#>
PREFIX dcterms:    <http://purl.org/dc/terms/>
PREFIX conversion: <http://purl.org/twc/vocab/conversion/>
PREFIX ov:         <http://open.vocab.org/terms/>
PREFIX roe:        <http://logd.tw.rpi.edu/source/epa-gov-mcmahon-ethan/dataset/environmental-reports/vocab/>
PREFIX e1:         <http://logd.tw.rpi.edu/source/epa-gov-mcmahon-ethan/dataset/environmental-reports/vocab/enhancement/1/>

SELECT distinct ?taxon ?id
WHERE {
  GRAPH <http://logd.tw.rpi.edu/source/epa-gov-mcmahon-ethan/dataset/environmental-reports/version/2011-Jan-12>  {
    [] roe:epa_web_taxonomy_term ?taxon .
    optional { ?taxon dcterms:identifier ?id }
    optional { ?taxon owl:sameAs ?o } filter(!bound(?o))
  }
}
```

### DRAFT


(TODO: consider materializing from row to external same-as resources: 
 :thing_1 e1:state_code_origin <http://dbpedia.org/resource/Alabama> .
On one hand it would allow loading this RDF into a store with dbpedia data and querying directly across them without having to know there are sameAs links. On the other, if you just wanted to query for { ds1147:thing_1 e1:state_code_origin ?origin }, materializing the sameAs assertions would return you several results instead of just one (which might be expected).
)

mock ups to illustrate other multi-typings:

```
conversion:enhance [
   a conv:ObjectSameAsEnhancement, conv:DefaultResourcePromotion;
   ov:csvCol           7;
   conv:property_name "state";
   conv:range          rdfs:Resource;
   conv:linksVia      <http://url.to/my_mappings.rdf>;
   conv:subjectOf      dcterms:identifier;
];

conversion:enhance [
   a conv:ObjectSameAsEnhancement; # If not other type, uses PredicateScopedResourcePromotion
   ov:csvCol           7;
   conv:property_name "state";
   conv:range          rdfs:Resource;
   conv:links_via      <http://url.to/my_mappings.rdf>;
   conv:subject_of     dcterms:identifier;
];
```


Put into ontology: (ObjectSameAsEnhancement rdfs:subClassOf ResourcePromotionResource)

Other datasets that benefit from this enhancement include [[Dataset 1330]].

```
prefix owl: <http://www.w3.org/2002/07/owl#>
select distinct ?o
where {
  ?o owl:sameAs ?e
}
```

### SubjectSameAsEnhancement parameter

```
conversion:enhance [
   a conv:SubjectSameAsEnhancement, conv:TypedResourcePromotionEnhancement;
   ov:csvCol           7;
   conv:property_name "state";
   conv:range          rdfs:Resource;
   conv:links_via      <http://url.to/my_mappings.rdf>;
   conv:subject_of      dcterms:identifier;
   # For TypedResourcePromotionEnhancement
   conv:type          "state";
];
```

Same multi-typed as ObjectSameAsEnhancement

e.g., nuclear reactor 957?