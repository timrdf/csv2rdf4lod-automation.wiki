<center>csv2rdf4lod-automation is licensed under the [Apache License, Version 2.0](https://github.com/timrdf/csv2rdf4lod-automation/wiki/License)</center>

See also [[Querying datasets created by csv2rdf4lod]].

([results](http://logd.tw.rpi.edu/sparql?query-option=text&query=PREFIX+dcterms%3A++++%3Chttp%3A%2F%2Fpurl.org%2Fdc%2Fterms%2F%3E%0D%0APREFIX+conversion%3A+%3Chttp%3A%2F%2Fpurl.org%2Ftwc%2Fvocab%2Fconversion%2F%3E%0D%0ASELECT+DISTINCT+%3Flayer+max%28%3Fmodified%29+as+%3Flast_modified+%3Ftriples+%0D%0AWHERE+{%0D%0A+++GRAPH+%3Chttp%3A%2F%2Flogd.tw.rpi.edu%2Fvocab%2FDataset%3E+{%0D%0A++++++%3Flayer+a+conversion%3ALayerDataset%3B%0D%0A+++++++++++++dcterms%3Amodified+%3Fmodified+.%0D%0A++++++{+%3Flayer+conversion%3Anum_triples+%3Ftriples+}+%0D%0A++++++UNION+%0D%0A++++++{+%3Flayer+void%3Asubset+[+conversion%3Anum_triples+%3Ftriples+]+}%0D%0A+++}%0D%0A}+ORDER+BY+%3Flast_modified&service-uri=&output=html&callback=&tqx=&tp=)):

```
PREFIX dcterms:    <http://purl.org/dc/terms/>
PREFIX conversion: <http://purl.org/twc/vocab/conversion/>
SELECT DISTINCT ?layer max(?modified) as ?last_modified ?triples 
WHERE {
   GRAPH <http://logd.tw.rpi.edu/vocab/Dataset> {
      ?layer a conversion:LayerDataset;
             dcterms:modified ?modified .
      { ?layer conversion:num_triples ?triples } 
      UNION 
      { ?layer void:subset [ conversion:num_triples ?triples ] }
   }
} ORDER BY ?last_modified
```
