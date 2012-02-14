<center>csv2rdf4lod-automation is licensed under the [Apache License, Version 2.0](https://github.com/timrdf/csv2rdf4lod-automation/wiki/License)</center>

See also [[Querying datasets created by csv2rdf4lod]].

### Finding the predicates that reference sameAs-linked resources

Predicates used in triples created from a column enhanced with a [[conversion:links_via]] refer to resources that can be `owl:sameAs`-linked to other resources. This query returns the predicates used and the datasets that use them to reference linked resources. It also mentions the lod-link file used to impose the `owl:sameAs` to begin with.
 
([results](http://logd.tw.rpi.edu/sparql?query-option=text&query=PREFIX+dcterms%3A++++%3Chttp%3A%2F%2Fpurl.org%2Fdc%2Fterms%2F%3E%0D%0APREFIX+ov%3A+++++++++%3Chttp%3A%2F%2Fopen.vocab.org%2Fterms%2F%3E%0D%0APREFIX+conversion%3A+%3Chttp%3A%2F%2Fpurl.org%2Ftwc%2Fvocab%2Fconversion%2F%3E%0D%0ASELECT+distinct+%3Flod_link+%3Fdataset+%3Fproperty%0D%0AWHERE+{%0D%0A++GRAPH+%3Chttp%3A%2F%2Flogd.tw.rpi.edu%2Fvocab%2FDataset%3E+{%0D%0A++++%3Fdataset+conversion%3Aconversion_process+[%0D%0A+++++++conversion%3Aenhance+[%0D%0A++++++++++conversion%3Alinks_via+%3Flod_link%3B%0D%0A++++++++++ov%3AcsvCol++++++++++++%3Fcol%3B%0D%0A+++++++]%3B%0D%0A++++]+.%0D%0A++++%3Fproperty+a+rdf%3AProperty%3B+%0D%0A++++++++++++++dcterms%3AisReferencedBy+%3Fdataset%3B%0D%0A++++++++++++++ov%3AcsvCol++++++++++++++%3Fcol+.%0D%0A++}%0D%0A}+ORDER+BY+%3Flod_link+%3Fdataset+%3Fproperty&service-uri=&output=html&callback=&tqx=&tp=)):

```
PREFIX dcterms:    <http://purl.org/dc/terms/>
PREFIX ov:         <http://open.vocab.org/terms/>
PREFIX conversion: <http://purl.org/twc/vocab/conversion/>
SELECT distinct ?lod_link ?dataset ?property
WHERE {
  GRAPH <http://logd.tw.rpi.edu/vocab/Dataset> {
    ?dataset conversion:conversion_process [
       conversion:enhance [
          conversion:links_via ?lod_link;
          ov:csvCol            ?col;
       ];
    ] .
    ?property a rdf:Property; 
              dcterms:isReferencedBy ?dataset;
              ov:csvCol              ?col .
  }
} ORDER BY ?lod_link ?dataset ?property
```

DRAFT:

```
PREFIX dcterms:    <http://purl.org/dc/terms/>
PREFIX ov:         <http://open.vocab.org/terms/>
PREFIX conversion: <http://purl.org/twc/vocab/conversion/>
SELECT distinct ?lod_link ?dataset ?property
WHERE {
  GRAPH <http://logd.tw.rpi.edu/vocab/Dataset> {
    ?dataset conversion:conversion_process [
       conversion:enhance [
          conversion:links_via ?lod_link;
          ov:csvCol            ?col;
       ];
    ] .
    ?property a rdf:Property; 
              dcterms:isReferencedBy ?dataset;
              ov:csvCol              ?col .
  }
  graph <http://purl.org/twc/vocab/conversion/SameAsDataset> {
    ?a ?property ?link .
  }
} ORDER BY ?lod_link ?dataset ?property
```

### Finding enhancement parameters that `conversion:includes` common enhancement parameters

TODO: included parameters should preserve their local reference and resolve to the web-accessible HTTP URI.

([results](http://logd.tw.rpi.edu/sparql?query-option=text&query=PREFIX+rdfs%3A+++++++%3Chttp%3A%2F%2Fwww.w3.org%2F2000%2F01%2Frdf-schema%23%3E%0D%0APREFIX+xsd%3A++++++++%3Chttp%3A%2F%2Fwww.w3.org%2F2001%2FXMLSchema%23%3E%0D%0APREFIX+dcterms%3A+%3Chttp%3A%2F%2Fpurl.org%2Fdc%2Fterms%2F%3E%0D%0APREFIX+ov%3A+++++++++%3Chttp%3A%2F%2Fopen.vocab.org%2Fterms%2F%3E%0D%0APREFIX+conversion%3A+%3Chttp%3A%2F%2Fpurl.org%2Ftwc%2Fvocab%2Fconversion%2F%3E%0D%0A%0D%0ASELECT+distinct+%3Fparams+%3Flayer%0D%0AWHERE+{%0D%0A++GRAPH+%3Chttp%3A%2F%2Flogd.tw.rpi.edu%2Fvocab%2FDataset%3E+{%0D%0A++++%3Flayer+conversion%3Aconversion_process+[%0D%0A++++++conversion%3Aincludes+%3Fparams%0D%0A++++]%0D%0A++}%0D%0A}order+by+%3Fparams+%3Flayer&service-uri=&output=html&callback=&tqx=&tp=)):

```
PREFIX rdfs:       <http://www.w3.org/2000/01/rdf-schema#>
PREFIX xsd:        <http://www.w3.org/2001/XMLSchema#>
PREFIX dcterms: <http://purl.org/dc/terms/>
PREFIX ov:         <http://open.vocab.org/terms/>
PREFIX conversion: <http://purl.org/twc/vocab/conversion/>

SELECT distinct ?params ?layer
WHERE {
  GRAPH <http://logd.tw.rpi.edu/vocab/Dataset> {
    ?layer conversion:conversion_process [
      conversion:includes ?params
    ]
  }
}order by ?params ?layer
```

_then every State, for example, would have a unique URI so they'd all be linked, and that URI would be linked to DBPedia (question is how do you count that, 1 link or lots) and then we have things like "foaf:homepage" for every one of the datasets in IOGDC - so those could be considered linked to FOAF - it is this latter that gives us the 100000s of links, but some people wouldn't consider it a link and others would..._
