|e_p| - |v_p| / |v_p| vs. |e_l| - |v_l|

enhance, verbatim, param, layer

DRAFT:

([results](http://logd.tw.rpi.edu/sparql?query-option=text&query=PREFIX+void%3A+++++++%3Chttp%3A%2F%2Frdfs.org%2Fns%2Fvoid%23%3E%0D%0APREFIX+conversion%3A+%3Chttp%3A%2F%2Fpurl.org%2Ftwc%2Fvocab%2Fconversion%2F%3E%0D%0A%0D%0ASELECT+*%0D%0AWHERE+{%0D%0A++GRAPH+%3Chttp%3A%2F%2Flogd.tw.rpi.edu%2Fvocab%2FDataset%3E+{%0D%0A++++%3Fversioned+%0D%0A+++++++a+conversion%3AVersionedDataset%3B%0D%0A+++++++void%3Asubset+%3FlayerD%0D%0A++++.%0D%0A++++%3FlayerD+%0D%0A+++++++a+conversion%3ALayerDataset%3B+%0D%0A+++++++conversion%3Aconversion_identifier+%3Flayer%0D%0A++++.%0D%0A++++{OPTIONAL+{%3FlayerD+conversion%3Anum_triples+%3Ftriples}}%0D%0A++++UNION%0D%0A++++{OPTIONAL+{%3FlayerD+void%3Asubset+[+a+conversion%3ADataset%3B+%0D%0A+++++++++++++++++++++++++++++++++++++conversion%3Anum_triples+%3Ftriples+]}}%0D%0A++}%0D%0A}&service-uri=&output=html&callback=&tqx=&tp=)):
```
PREFIX void:       <http://rdfs.org/ns/void#>
PREFIX conversion: <http://purl.org/twc/vocab/conversion/>

SELECT *
WHERE {
  GRAPH <http://logd.tw.rpi.edu/vocab/Dataset> {
    ?versioned 
       a conversion:VersionedDataset;
       void:subset ?layerD
    .
    ?layerD 
       a conversion:LayerDataset; 
       conversion:conversion_identifier ?layer
    .
    {OPTIONAL {?layerD conversion:num_triples ?triples}}
    UNION
    {OPTIONAL {?layerD void:subset [ a conversion:Dataset; 
                                     conversion:num_triples ?triples ]}}
  }
}
```

```
PREFIX void:       <http://rdfs.org/ns/void#>
PREFIX conversion: <http://purl.org/twc/vocab/conversion/>

SELECT ?layerD count(*) as ?count
WHERE {
  GRAPH <http://logd.tw.rpi.edu/vocab/Dataset> {
    ?versioned 
       a conversion:VersionedDataset;
       void:subset ?layerD
    .
    ?layerD 
       a conversion:LayerDataset; 
       conversion:conversion_identifier ?layer
    .
    {OPTIONAL {?layerD conversion:num_triples ?triples}}
    UNION
    {OPTIONAL {?layerD void:subset [ a conversion:Dataset; 
                                     conversion:num_triples ?triples ]}}
  }
} group by ?layerD order by desc(?count)
```

TODO: from download time to last conversion time (or last publish to full named graph time). (use case: data-gov 4383)

### Related 
* <http://semanticweb.com/measuring-success-with-the-right-numbers_b18827>
* <http://www.slideshare.net/cygri/investigating-community-implementation-of-the-goodrelations-ontology>
* <http://blogs.talis.com/platform-consulting/2011/05/04/triplification>
* <http://www.assembla.com/spaces/silk/wiki/dg7jfup58r4jZseJe5cbLA>
* <http://microsites.oii.ox.ac.uk/tidsr/>