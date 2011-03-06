`sparql-service-descriptions.xsl` queries a SPARQL endpoint for all named graphs and returns a [SPARQL Service Description](http://www.w3.org/TR/2010/WD-sparql11-service-description-20100126/)

Loading the following RDF into <http://logd.tw.rpi.edu:8890/sparql>'s named graph <https://github.com/timrdf/csv2rdf4lod-automation/wiki/Naming-sparql-service-description%27s-sd%3ANamedGraph>:

```
@prefix sd: <http://www.w3.org/ns/sparql-service-description#> .

[] a sd:Service; 
   sd:url <http://logd.tw.rpi.edu:8890/sparql>;
   sd:defaultDatasetDescription [
      a sd:Dataset;
      sd:namedGraph [
         a sd:NamedGraph;
         sd:name 
      <https://github.com/timrdf/csv2rdf4lod-automation/wiki/Naming-sparql-service-description%27s-sd%3ANamedGraph>;
      ];
  ]
.
```

We can query it using:

```
PREFIX sd: <http://www.w3.org/ns/sparql-service-description#>

CONSTRUCT { ?endpoints_named_graph ?p ?o }
WHERE {
  GRAPH 
  <https://github.com/timrdf/csv2rdf4lod-automation/wiki/Naming-sparql-service-description%27s-sd%3ANamedGraph> {
     [] sd:url <http://logd.tw.rpi.edu:8890/sparql>;
        sd:defaultDatasetDescription [
           sd:namedGraph ?endpoints_named_graph
        ]
     .
     ?endpoints_named_graph 
        sd:name 
     <https://github.com/timrdf/csv2rdf4lod-automation/wiki/Naming-sparql-service-description%27s-sd%3ANamedGraph>;
        ?p ?o .
   }
}
```