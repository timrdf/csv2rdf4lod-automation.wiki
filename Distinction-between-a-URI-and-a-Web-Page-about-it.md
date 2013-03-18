<center>csv2rdf4lod-automation is licensed under the [Apache License, Version 2.0](https://github.com/timrdf/csv2rdf4lod-automation/wiki/License)</center>

[dbpedia](http://www.geonames.org/ontology/documentation.html) describes this with very well with an example.

How many pointers to web pages are loaded in the triple store? ([results](http://logd.tw.rpi.edu/sparql?query-option=text&query=PREFIX+foaf%3A+%3Chttp%3A%2F%2Fxmlns.com%2Ffoaf%2F0.1%2F%3E%0D%0A%0D%0ASELECT+%3Fgraph+count%28*%29+as+%3Fcount%0D%0AWHERE+{%0D%0A++GRAPH+%3Fgraph+{%0D%0A++++%3Furi+foaf%3AisPrimaryTopicOf+%3Fpage%0D%0A++}%0D%0A++filter+%28%3Furi+!%3D+%3Fpage%29%0D%0A}+GROUP+BY+%3Fgraph+ORDER+BY+desc%28%3Fcount%29&service-uri=&output=html&callback=&tqx=&tp=)):
```
PREFIX foaf: <http://xmlns.com/foaf/0.1/>

SELECT ?graph count(*) as ?count
WHERE {
  GRAPH ?graph {
    ?uri foaf:isPrimaryTopicOf ?page
  }
  filter (?uri != ?page) # This is just to make a point, they are never equal.
} GROUP BY ?graph ORDER BY desc(?count)
```

### Related work

* http://dbooth.org/2012/fyn/Booth-fyn.pdf

### Historical notes

* <http://logd.tw.rpi.edu/lab/faq/which_logd_uri_has_web_page>