<center>csv2rdf4lod-automation is licensed under the [Apache License, Version 2.0](https://github.com/timrdf/csv2rdf4lod-automation/wiki/License)</center>

See [[conversion:Enhancement]].

### Introduction

Objects that are [promoted to Resources](conversion:range rdfs:Resource) may be linked to external resources. A list of RDF files containing mappings and a list of predicates to query those mappings may be specified (with __conversion:links_via__ and [[conversion:subject_of]], respectively). All predicates listed by `conversion:subject_of` will be used in all files listed by `conversion:links_via`. To express more granular control, use multiple ObjectSameAsEnhancements listing different files and predicates.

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



### Relationship to `owl:InverseFunctionalProperty`
__convesion:links_via__ cites lod-link files that should be used to perform locally scoped `owl:InverseFunctionalProperty` or `owl:FunctionalProperty` reasoning to derive an `owl:sameAs` for the subject or object of a triple created during conversion.

### Writing the enhancement parameters

e.g. [data-gov's 1147 dataset](http://logd.tw.rpi.edu/source/data-gov/dataset/1147/version/2009-Oct-07)

[countyoutflow0708.csv.e1.params.ttl](http://logd.tw.rpi.edu/source/data-gov/provenance_file/1147/version/2009-Oct-07/manual/countyoutflow0708.csv.e1.params.ttl):

```
@prefix dcterms: <http://purl.org/dc/terms/> .
@prefix :        <http://logd.tw.rpi.edu/source/data-gov/dataset/1147/params/enhancement/1/> .
 
:dataset a void:Dataset;
 
   conversion:base_uri           "http://logd.tw.rpi.edu"^^xsd:anyURI;
   conversion:source_identifier  "data-gov";
   conversion:dataset_identifier "1147";
   conversion:dataset_version    "2009-Oct-08";
   conversion:conversion_process [
      a conversion:RawConversionProcess;
      conversion:enhancement_identifier "1";
      conversion:enhance [
         ov:csvCol           1;
         ov:csvHeader       "State_Code_Origin";
         conversion:property_name "state_code_origin";
         conversion:range          rdfs:Resource;
         a conversion:TypedResourcePromotionEnhancement;
         conversion:range_name    "state";
 
         a conversion:ObjectSameAsEnhancementViaLookup;
         conversion:links_via <http://www.rpi.edu/~lebot/lod-links/state-fips-dbpedia.ttl>,
                              <http://www.rpi.edu/~lebot/lod-links/state-fips-geonames.ttl>,
                              <http://www.rpi.edu/~lebot/lod-links/state-fips-govtrack.ttl>,
                              <http://logd.tw.rpi.edu/source/twc-rpi-edu/file/instance-hub-us-states-and-territories/version/2011-Apr-09/conversion/instance-hub-us-states-and-territories.csv.e1.ttl>;
         conversion:subject_of dcterms:identifier;
         # a conversion:DirectSameAsEnhancement; # This will reference any matching external URIs, too.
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

### conversion:subject_of

`conversion:subject_of` can be used to specify the property used to link. For example, the lod-link file gives the identifiers as `your:foo`, specifying `conversion:subject_of your:foo` will achieve the same as above but use `your:foo` instead of the default `dcterms:identifier`.

```
@prefix dcterms: <http://purl.org/dc/terms/> .
 
state-fips-dbpedia.ttl:
 <http://dbpedia.org/resource/Alabama> your:foo "AL", "01", "Alabama", "ALABAMA", "alabama" .
state-fips-geonames.ttl:
 <http://sws.geonames.org/4829764/> your:foo "AL", "01", "Alabama", "ALABAMA", "alabama" .
state-fips-govtrack.ttl
 <http://www.rdfabout.com/rdf/usgov/geo/us/AL> your:foo "01", "AL", "Alabama", "ALABAMA", "alabama" .
```

```
      conversion:enhance [
         ov:csvCol           1;
         ov:csvHeader       "State_Code_Origin";
         conversion:property_name "state_code_origin";
         conversion:range          rdfs:Resource;

         conversion:links_via <http://your.org/lod-links-file>;
         conversion:subject_of your:foo;
      ];
```

### Example: lod-linking countries

Thanks to [Maryam](http://tw.rpi.edu/instances/MaryamFazel-Zarandi) for this example from her enhancements to World Bank's [World Development Indicators dataset](http://logd.tw.rpi.edu/source/data-worldbank-org/dataset/world-development-index/version/2011-May-05):

```
     conversion:enhance [
        ov:csvCol          3;
        ov:csvHeader       "Country Code";
        conversion:label   "country";
        conversion:property_name "country";
        conversion:comment "";
        conversion:range_template "[/sd]typed/country/[.]";
        conversion:range   rdfs:Resource;
        conversion:range_name   "Country";

        a conversion:ObjectSameAsEnhancement;
        conversion:links_via <http://www.cs.utoronto.ca/~mfazel/lod-links/country-dbpedia.ttl>;
        conversion:subject_of dcterms:identifier;    
```

### Queries

What predicates point to something that is owl:sameAs something else ([results](http://logd.tw.rpi.edu/sparql?query-option=text&query=PREFIX+owl%3A++++++++%3Chttp%3A%2F%2Fwww.w3.org%2F2002%2F07%2Fowl%23%3E%0D%0APREFIX+dcterms%3A++++%3Chttp%3A%2F%2Fpurl.org%2Fdc%2Fterms%2F%3E%0D%0APREFIX+conversion%3A+%3Chttp%3A%2F%2Fpurl.org%2Ftwc%2Fvocab%2Fconversion%2F%3E%0D%0APREFIX+ov%3A+++++++++%3Chttp%3A%2F%2Fopen.vocab.org%2Fterms%2F%3E%0D%0APREFIX+e1%3A+++++++++%3Chttp%3A%2F%2Flogd.tw.rpi.edu%2Fsource%2Fepa-gov-mcmahon-ethan%2Fdataset%2Fenvironmental-reports%2Fvocab%2Fenhancement%2F1%2F%3E%0D%0A%0D%0ASELECT+distinct+%3Fpredicate%0D%0AWHERE+{%0D%0A++GRAPH+%3Chttp%3A%2F%2Flogd.tw.rpi.edu%2Fsource%2Fepa-gov-mcmahon-ethan%2Fdataset%2Fenvironmental-reports%2Fversion%2F2011-Jan-12%3E++{%0D%0A++++%3Fs+%3Fpredicate+%3Flink+.%0D%0A++++++++++++++++++%3Flink+owl%3AsameAs+%3Fo+.%0D%0A++++++++++++++++++++++++optional+{+%3Fo+dcterms%3AisReferencedBy+%3Fdataset+}+%0D%0A+++++++++++++++++++++++++++++++++++++++++++++++filter%28!bound%28%3Fdataset%29%29%0D%0A++}%0D%0A}&service-uri=&output=html&callback=&tqx=&tp=))?

```
PREFIX owl:        <http://www.w3.org/2002/07/owl#>
PREFIX dcterms:    <http://purl.org/dc/terms/>
PREFIX conversion: <http://purl.org/twc/vocab/conversion/>
PREFIX ov:         <http://open.vocab.org/terms/>
PREFIX e1:  <http://logd.tw.rpi.edu/source/epa-gov-mcmahon-ethan/dataset/environmental-reports/vocab/enhancement/1/>

SELECT distinct ?predicate
WHERE {
  GRAPH <http://logd.tw.rpi.edu/source/epa-gov-mcmahon-ethan/dataset/environmental-reports/version/2011-Jan-12>  {
    ?s ?predicate ?link .
                  ?link owl:sameAs ?o .
                        optional { ?o dcterms:isReferencedBy ?dataset } 
                                               filter(!bound(?dataset))
  }
}
```

Quality Assurance: For a predicate that we expect to point to a lod-linked resource, which objects did not link ([results](http://logd.tw.rpi.edu/sparql?query-option=text&query=PREFIX+owl%3A++++++++%3Chttp%3A%2F%2Fwww.w3.org%2F2002%2F07%2Fowl%23%3E%0D%0APREFIX+dcterms%3A++++%3Chttp%3A%2F%2Fpurl.org%2Fdc%2Fterms%2F%3E%0D%0APREFIX+conversion%3A+%3Chttp%3A%2F%2Fpurl.org%2Ftwc%2Fvocab%2Fconversion%2F%3E%0D%0APREFIX+ov%3A+++++++++%3Chttp%3A%2F%2Fopen.vocab.org%2Fterms%2F%3E%0D%0APREFIX+roe%3A++++++++%3Chttp%3A%2F%2Flogd.tw.rpi.edu%2Fsource%2Fepa-gov-mcmahon-ethan%2Fdataset%2Fenvironmental-reports%2Fvocab%2F%3E%0D%0APREFIX+e1%3A+++++++++%3Chttp%3A%2F%2Flogd.tw.rpi.edu%2Fsource%2Fepa-gov-mcmahon-ethan%2Fdataset%2Fenvironmental-reports%2Fvocab%2Fenhancement%2F1%2F%3E%0D%0A%0D%0ASELECT+distinct+%3Ftaxon+%3Fid%0D%0AWHERE+{%0D%0A++GRAPH+%3Chttp%3A%2F%2Flogd.tw.rpi.edu%2Fsource%2Fepa-gov-mcmahon-ethan%2Fdataset%2Fenvironmental-reports%2Fversion%2F2011-Jan-12%3E++{%0D%0A++++[]+roe%3Aepa_web_taxonomy_term+%3Ftaxon+.%0D%0A++++optional+{+%3Ftaxon+dcterms%3Aidentifier+%3Fid+}%0D%0A++++optional+{+%3Ftaxon+owl%3AsameAs+%3Fo+}+filter%28!bound%28%3Fo%29%29%0D%0A++}%0D%0A}&service-uri=&output=html&callback=&tqx=&tp=))?

```sparql
PREFIX owl:        <http://www.w3.org/2002/07/owl#>
PREFIX dcterms:    <http://purl.org/dc/terms/>
PREFIX conversion: <http://purl.org/twc/vocab/conversion/>
PREFIX ov:         <http://open.vocab.org/terms/>
PREFIX roe: <http://logd.tw.rpi.edu/source/epa-gov-mcmahon-ethan/dataset/environmental-reports/vocab/>
PREFIX e1:  <http://logd.tw.rpi.edu/source/epa-gov-mcmahon-ethan/dataset/environmental-reports/vocab/enhancement/1/>

SELECT distinct ?taxon ?id
WHERE {
  GRAPH <http://logd.tw.rpi.edu/source/epa-gov-mcmahon-ethan/dataset/environmental-reports/version/2011-Jan-12>  {
    [] roe:epa_web_taxonomy_term ?taxon .
    optional { ?taxon dcterms:identifier ?id }
    optional { ?taxon owl:sameAs ?o } filter(!bound(?o))
  }
}
```

What datasets use which lod-link files ([results](http://logd.tw.rpi.edu/sparql?query-option=text&query=prefix+geonames%3A+++%3Chttp%3A%2F%2Fwww.geonames.org%2Fontology%23%3E%0D%0Aprefix+conversion%3A+%3Chttp%3A%2F%2Fpurl.org%2Ftwc%2Fvocab%2Fconversion%2F%3E%0D%0A%0D%0Aselect+%3Fdataset+%3Fe+%3Flodlinks%0D%0Awhere+{%0D%0A++graph+%3Chttp%3A%2F%2Fpurl.org%2Ftwc%2Fvocab%2Fconversion%2FConversionProcess%3E+{%0D%0A++++%3Fdataset+conversion%3Aconversion_process+[%0D%0A++++++conversion%3Aenhancement_identifier+%3Fe%3B%0D%0A++++++conversion%3Aenhance+[+%0D%0A++++++++conversion%3Alinks_via+%3Flodlinks%0D%0A++++++]%0D%0A++++]+%0D%0A++}%0D%0A}order+by+desc%28%3Fe%29+%3Fdataset+%3Flodlinks&service-uri=&output=html&callback=&tqx=&tp=))?
```
prefix conversion: <http://purl.org/twc/vocab/conversion/>

select ?dataset ?e ?lodlinks
where {
  graph <http://purl.org/twc/vocab/conversion/ConversionProcess> {
    ?dataset conversion:conversion_process [
      conversion:enhancement_identifier ?e;
      conversion:enhance [ 
        conversion:links_via ?lodlinks
      ]
    ] 
  }
}order by desc(?e) ?dataset ?lodlinks
```

Which lod-link files are the most popular ([results](http://logd.tw.rpi.edu/sparql?query-option=text&query=prefix+conversion%3A+%3Chttp%3A%2F%2Fpurl.org%2Ftwc%2Fvocab%2Fconversion%2F%3E%0D%0A%0D%0Aselect+%3Flodlinks+count%28*%29+as+%3Fcount%0D%0Awhere+{%0D%0A++graph+%3Chttp%3A%2F%2Fpurl.org%2Ftwc%2Fvocab%2Fconversion%2FConversionProcess%3E+{%0D%0A++++%3Fdataset+conversion%3Aconversion_process+[%0D%0A++++++conversion%3Aenhance+[+%0D%0A++++++++conversion%3Alinks_via+%3Flodlinks%0D%0A++++++]%0D%0A++++]+%0D%0A++}%0D%0A}+group+by+%3Flodlinks+order+by+desc%28%3Fcount%29&service-uri=&output=html&callback=&tqx=&tp=))?
```
prefix conversion: <http://purl.org/twc/vocab/conversion/>

select ?lodlinks count(*) as ?count
where {
  graph <http://purl.org/twc/vocab/conversion/ConversionProcess> {
    ?dataset conversion:conversion_process [
      conversion:enhance [ 
        conversion:links_via ?lodlinks
      ]
    ] 
  }
} group by ?lodlinks order by desc(?count)
```
### Case Insensitivity

```
a conversion:CaseInsensitiveLODLink;
```

### See also

* [[csv2rdf4lod in use]] for a list of lod-link files.

See also [[conversion:range_template]] to control the URI produced for an object. This allows direct connection because the URI for the new entity will be identical to the URI of the external entity. [[conversion:domain_template]] does the same thing for naming the subject.

P. Bouquet, H. Stoermer, and D. Giacomuzzi. OKKAM: Enabling a Web of Entities.	In I3: Identity, Identifiers, Identification. Proceedings of the WWW2007 Workshop on Entity-Centric Approaches to Information and Knowledge Management on the Web, Banff, Canada, May 8, 2007., CEUR Workshop Proceedings, ISSN 1613-0073, May 2007. online <http://CEUR-WS.org/Vol-249/submission_150.pdf>.

### DRAFT


__Regarding materializing from row to external same-as resources__

``` 
 :thing_1 e1:state_code_origin <http://dbpedia.org/resource/Alabama> .
```

On one hand it would allow loading this RDF into a store with DBPedia data and querying directly across them without having to know there are owl:sameAs links. On the other, if you just wanted to query for `ds1147:thing_1 e1:state_code_origin ?origin `, materializing the owl:sameAs assertions would return you several results instead of just one (which might be expected).

__SubjectSameAsEnhancement parameter__

Although it is much more common that an object will need to link to an external entity, the subject may need to as well. For example, many tables describing the same nuclear plants should be linked. However, [[conversion:domain_template]] can be used to rename the subject to overlap directly with the name of the external entity. This more direct approach can also be done for the object using [[conversion:range_template]].

```
conversion:enhance [
   a conversion:SubjectSameAsEnhancement, conversion:TypedResourcePromotionEnhancement;
   ov:csvCol           7;
   conversion:property_name "state";
   conversion:range          rdfs:Resource;
   conversion:links_via      <http://url.to/my_mappings.rdf>;
   conversion:subject_of      dcterms:identifier;
   # For TypedResourcePromotionEnhancement
   conversion:type          "state";
];
```

Same multi-typed as ObjectSameAsEnhancement

e.g., nuclear reactor 957?