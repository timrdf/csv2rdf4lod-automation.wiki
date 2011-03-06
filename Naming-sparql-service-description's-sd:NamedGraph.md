`sparql-service-descriptions.xsl` queries a SPARQL endpoint for all named graphs and returns a [SPARQL Service Description](http://www.w3.org/TR/2010/WD-sparql11-service-description-20100126/)

```
@prefix sd: <http://www.w3.org/ns/sparql-service-description#> .

[] a sd:Service; 
   sd:url <http://logd.tw.rpi.edu:8890/sparql>;
   sd:defaultDatasetDescription [
      a sd:Dataset;
      sd:namedGraph [
         a sd:NamedGraph;
         sd:name <https://github.com/timrdf/csv2rdf4lod-automation/wiki/Naming-sparql-service-description%27s-sd%3ANamedGraph>;
      ];
.
```