<center>csv2rdf4lod-automation is licensed under the [Apache License, Version 2.0](https://github.com/timrdf/csv2rdf4lod-automation/wiki/License)</center>

(Earlier work after initial provenance crawl is in [this demo](http://logd.tw.rpi.edu/demo/data_gov_survey_dataset_modification_dates_compared).)

Find the latest two versions of the [HTTP redirect crawls](<http://logd.tw.rpi.edu/source/twc-rpi-edu/dataset/data-pointer-http-headers>) ([results](http://logd.tw.rpi.edu/sparql?query-option=text&query=PREFIX+dcterms%3A++++%3Chttp%3A%2F%2Fpurl.org%2Fdc%2Fterms%2F%3E%0D%0APREFIX+conversion%3A+%3Chttp%3A%2F%2Fpurl.org%2Ftwc%2Fvocab%2Fconversion%2F%3E%0D%0ASELECT+distinct%28%3Fversioned%29%0D%0AWHERE+{%0D%0A++GRAPH+%3Chttp%3A%2F%2Flogd.tw.rpi.edu%2Fvocab%2FDataset%3E+{%0D%0A++++%3Chttp%3A%2F%2Flogd.tw.rpi.edu%2Fsource%2Ftwc-rpi-edu%2Fdataset%2Fdata-pointer-http-headers%3E+void%3Asubset+%3Fversioned+.%0D%0A++++optional+{+%3Fversioned+dcterms%3Amodified+%3Fmodified+}%0D%0A++}%0D%0A}+order+by+desc%28%3Fmodified%29+limit+2%0D%0A&service-uri=&output=html&callback=&tqx=&tp=)):

```
PREFIX dcterms:    <http://purl.org/dc/terms/>
PREFIX conversion: <http://purl.org/twc/vocab/conversion/>
SELECT distinct(?versioned)
WHERE {
  GRAPH <http://logd.tw.rpi.edu/vocab/Dataset> {
    <http://logd.tw.rpi.edu/source/twc-rpi-edu/dataset/data-pointer-http-headers> void:subset ?versioned .
    optional { ?versioned dcterms:modified ?modified }
  }
} order by desc(?modified) limit 2
```

Redirect chain for retrieving data-gov's 1554 ([results](http://logd.tw.rpi.edu/sparql?query-option=text&query=PREFIX+dcterms%3A++++%3Chttp%3A%2F%2Fpurl.org%2Fdc%2Fterms%2F%3E%0D%0APREFIX+conversion%3A+%3Chttp%3A%2F%2Fpurl.org%2Ftwc%2Fvocab%2Fconversion%2F%3E%0D%0APREFIX+irw%3A++++++++%3Chttp%3A%2F%2Fwww.ontologydesignpatterns.org%2Font%2Fweb%2Firw.owl%23%3E%0D%0A%0D%0ASELECT+*%0D%0AWHERE+{%0D%0A++GRAPH+%3Chttp%3A%2F%2Flogd.tw.rpi.edu%2Fsource%2Ftwc-rpi-edu%2Fdataset%2Fdata-pointer-http-headers%2Fversion%2F2011-Mar-05%3E+{%0D%0A++++{+%3Fa+irw%3ArefersTo+%3FrefersTo+}%0D%0A++++union%0D%0A++++{+%3Fb+irw%3AredirectsTo+%3FredirectsTo+}%0D%0A++}%0D%0A++filter%28regex%28str%28%3Fa%29%2C%271554%27%29+||+regex%28str%28%3Fb%29%2C%271554%27%29+||+%0D%0A+++++++++regex%28str%28%3FrefersTo%29%2C%271554%27%29+||+regex%28str%28%3FredirectsTo%29%2C%271554%27%29%29%0D%0A}&service-uri=&output=html&callback=&tqx=&tp=)):
```
PREFIX dcterms:    <http://purl.org/dc/terms/>
PREFIX conversion: <http://purl.org/twc/vocab/conversion/>
PREFIX irw:        <http://www.ontologydesignpatterns.org/ont/web/irw.owl#>

SELECT *
WHERE {
  GRAPH <http://logd.tw.rpi.edu/source/twc-rpi-edu/dataset/data-pointer-http-headers/version/2011-Mar-05> {
    { ?a irw:refersTo ?refersTo }
    union
    { ?b irw:redirectsTo ?redirectsTo }
  }
  filter(regex(str(?a),'1554') || regex(str(?b),'1554') || 
         regex(str(?refersTo),'1554') || regex(str(?redirectsTo),'1554'))
}
```

Where we started the chain ([results](http://logd.tw.rpi.edu/sparql?query-option=text&query=PREFIX+ov%3A+%3Chttp%3A%2F%2Fopen.vocab.org%2Fterms%2F%3E%0D%0APREFIX+dcterms%3A++++%3Chttp%3A%2F%2Fpurl.org%2Fdc%2Fterms%2F%3E%0D%0APREFIX+conversion%3A+%3Chttp%3A%2F%2Fpurl.org%2Ftwc%2Fvocab%2Fconversion%2F%3E%0D%0APREFIX+irw%3A++++++++%3Chttp%3A%2F%2Fwww.ontologydesignpatterns.org%2Font%2Fweb%2Firw.owl%23%3E%0D%0A%0D%0ASELECT+*%0D%0AWHERE+{%0D%0A++GRAPH+%3Chttp%3A%2F%2Fpurl.org%2Ftwc%2Fvocab%2Fconversion%2FMetaDataset%3E+{%0D%0A++++{+%3Fs+ov%3AcsvRow+[]%3B+%3Fp+%3Fo+}%0D%0A++}%0D%0A++filter%28regex%28str%28%3Fs%29%2C%271554%27%29+||+regex%28str%28%3Fo%29%2C%271554%27%29%29%0D%0A}&service-uri=&output=html&callback=&tqx=&tp=)):

```
PREFIX ov:         <http://open.vocab.org/terms/>
PREFIX dcterms:    <http://purl.org/dc/terms/>
PREFIX conversion: <http://purl.org/twc/vocab/conversion/>
PREFIX irw:        <http://www.ontologydesignpatterns.org/ont/web/irw.owl#>

SELECT *
WHERE {
  GRAPH <http://purl.org/twc/vocab/conversion/MetaDataset> {
    { ?dataset ov:csvRow []; ?p ?url }
  }
  filter(regex(str(?dataset),'1554') || regex(str(?url),'1554'))
}
```

Dataset URIs and their final data file source ([results](http://logd.tw.rpi.edu/sparql?query-option=text&query=PREFIX+dcterms%3A++++%3Chttp%3A%2F%2Fpurl.org%2Fdc%2Fterms%2F%3E%0D%0APREFIX+ov%3A+++++++++%3Chttp%3A%2F%2Fopen.vocab.org%2Fterms%2F%3E%0D%0APREFIX+irw%3A++++++++%3Chttp%3A%2F%2Fwww.ontologydesignpatterns.org%2Font%2Fweb%2Firw.owl%23%3E%0D%0APREFIX+conversion%3A+%3Chttp%3A%2F%2Fpurl.org%2Ftwc%2Fvocab%2Fconversion%2F%3E%0D%0A%0D%0ASELECT+%3Fdataset+%3Factual_source%0D%0AWHERE+{%0D%0A++GRAPH+%3Chttp%3A%2F%2Fpurl.org%2Ftwc%2Fvocab%2Fconversion%2FMetaDataset%3E+{%0D%0A++++%3Fdataset+foaf%3Ahomepage+%3Fdetails+.%0D%0A++}%0D%0A++GRAPH+%3Chttp%3A%2F%2Flogd.tw.rpi.edu%2Fsource%2Ftwc-rpi-edu%2Fdataset%2Fdata-pointer-http-headers%2Fversion%2F2011-Mar-05%3E+{%0D%0A++++%3Fdetails++irw%3AredirectsTo+%3Fraw+.%0D%0A++++%3Fraw++++++irw%3ArefersTo++++%3Fdownload+.%0D%0A++++%3Fdownload+irw%3AredirectsTo+%3Factual_source+.%0D%0A++}%0D%0A}&service-uri=&output=html&callback=&tqx=&tp=)):

NOTE: It would be VERY beneficial to have a transitive/chained property to get from `?details` to `?actual_source` - we should **not** be hard-coding this path.

```
PREFIX dcterms:    <http://purl.org/dc/terms/>
PREFIX ov:         <http://open.vocab.org/terms/>
PREFIX irw:        <http://www.ontologydesignpatterns.org/ont/web/irw.owl#>
PREFIX conversion: <http://purl.org/twc/vocab/conversion/>

SELECT ?dataset ?actual_source
WHERE {
  GRAPH <http://purl.org/twc/vocab/conversion/MetaDataset> {
    ?dataset foaf:homepage ?details .
  }
  GRAPH <http://logd.tw.rpi.edu/source/twc-rpi-edu/dataset/data-pointer-http-headers/version/2011-Mar-05> {
    ?details  irw:redirectsTo ?raw .
    ?raw      irw:refersTo    ?download .
    ?download irw:redirectsTo ?actual_source .
  }
}
```

Pulling in claimed sources ([results](http://logd.tw.rpi.edu/sparql?query-option=text&query=PREFIX+dcterms%3A++++%3Chttp%3A%2F%2Fpurl.org%2Fdc%2Fterms%2F%3E%0D%0APREFIX+ov%3A+++++++++%3Chttp%3A%2F%2Fopen.vocab.org%2Fterms%2F%3E%0D%0APREFIX+irw%3A++++++++%3Chttp%3A%2F%2Fwww.ontologydesignpatterns.org%2Font%2Fweb%2Firw.owl%23%3E%0D%0APREFIX+conversion%3A+%3Chttp%3A%2F%2Fpurl.org%2Ftwc%2Fvocab%2Fconversion%2F%3E%0D%0APREFIX+e1%3A+++++++++%3Chttp%3A%2F%2Flogd.tw.rpi.edu%2Fsource%2Fdata-gov%2Fdataset%2F92%2Fvocab%2Fenhancement%2F1%2F%3E%0D%0A%0D%0ASELECT+%3Fdataset+%3Fclaimed_source+%3Factual_source%0D%0AWHERE+{%0D%0A++GRAPH+%3Chttp%3A%2F%2Fpurl.org%2Ftwc%2Fvocab%2Fconversion%2FMetaDataset%3E+{%0D%0A++++%3Fdataset+foaf%3Ahomepage+%3Fdetails%3B+e1%3Aagency+%3Fclaimed_source+.%0D%0A++}%0D%0A++GRAPH+%3Chttp%3A%2F%2Flogd.tw.rpi.edu%2Fsource%2Ftwc-rpi-edu%2Fdataset%2Fdata-pointer-http-headers%2Fversion%2F2011-Mar-05%3E+{%0D%0A++++%3Fdetails++irw%3AredirectsTo+%3Fraw+.%0D%0A++++%3Fraw++++++irw%3ArefersTo++++%3Fdownload+.%0D%0A++++%3Fdownload+irw%3AredirectsTo+%3Factual_source+.%0D%0A++}%0D%0A}+order+by+%3Fclaimed_source+%3Factual_source&service-uri=&output=html&callback=&tqx=&tp=)):

```
PREFIX dcterms:    <http://purl.org/dc/terms/>
PREFIX ov:         <http://open.vocab.org/terms/>
PREFIX irw:        <http://www.ontologydesignpatterns.org/ont/web/irw.owl#>
PREFIX conversion: <http://purl.org/twc/vocab/conversion/>
PREFIX e1:         <http://logd.tw.rpi.edu/source/data-gov/dataset/92/vocab/enhancement/1/>

SELECT ?dataset ?claimed_source ?actual_source
WHERE {
  GRAPH <http://purl.org/twc/vocab/conversion/MetaDataset> {
    ?dataset foaf:homepage ?details; e1:agency ?claimed_source .
  }
  GRAPH <http://logd.tw.rpi.edu/source/twc-rpi-edu/dataset/data-pointer-http-headers/version/2011-Mar-05> {
    ?details  irw:redirectsTo ?raw .
    ?raw      irw:refersTo    ?download .
    ?download irw:redirectsTo ?actual_source .
  }
} order by ?claimed_source ?actual_source
```

(DRAFT) Where the final redirects change? ([results](http://logd.tw.rpi.edu/sparql?query-option=text&query=PREFIX+dcterms%3A++++%3Chttp%3A%2F%2Fpurl.org%2Fdc%2Fterms%2F%3E%0D%0APREFIX+ov%3A+++++++++%3Chttp%3A%2F%2Fopen.vocab.org%2Fterms%2F%3E%0D%0APREFIX+irw%3A++++++++%3Chttp%3A%2F%2Fwww.ontologydesignpatterns.org%2Font%2Fweb%2Firw.owl%23%3E%0D%0APREFIX+conversion%3A+%3Chttp%3A%2F%2Fpurl.org%2Ftwc%2Fvocab%2Fconversion%2F%3E%0D%0A%0D%0ASELECT+%3Fdataset+%3Factual_source1+%3Factual_source2%0D%0AWHERE+{%0D%0A++GRAPH+%3Chttp%3A%2F%2Fpurl.org%2Ftwc%2Fvocab%2Fconversion%2FMetaDataset%3E+{%0D%0A++++%3Fdataset+foaf%3Ahomepage+%3Fdetails+.%0D%0A++}%0D%0A++GRAPH+%3Chttp%3A%2F%2Flogd.tw.rpi.edu%2Fsource%2Ftwc-rpi-edu%2Fdataset%2Fdata-pointer-http-headers%2Fversion%2F2011-Mar-05%3E+{%0D%0A+++%3Fdetails+++irw%3AredirectsTo++%3Fraw1+.%0D%0A+++%3Fraw1++++++irw%3ArefersTo++++%3Fdownload1+.%0D%0A+++%3Fdownload1+irw%3AredirectsTo+%3Factual_source1+.%0D%0A++}%0D%0A++OPTIONAL+{%0D%0A++++GRAPH+%3Chttp%3A%2F%2Flogd.tw.rpi.edu%2Fsource%2Ftwc-rpi-edu%2Fdataset%2Fdata-pointer-http-headers%2Fversion%2F2011-Mar-02%3E+{%0D%0A++++++%3Fdetails+++irw%3AredirectsTo+%3Fraw2+.%0D%0A++++++%3Fraw2++++++irw%3ArefersTo++++%3Fdownload2+.%0D%0A++++++%3Fdownload2+irw%3AredirectsTo+%3Factual_source2+.%0D%0A++++}%0D%0A++}%0D%0A}%0D%0A&service-uri=&output=html&callback=&tqx=&tp=)):

```
PREFIX dcterms:    <http://purl.org/dc/terms/>
PREFIX ov:         <http://open.vocab.org/terms/>
PREFIX irw:        <http://www.ontologydesignpatterns.org/ont/web/irw.owl#>
PREFIX conversion: <http://purl.org/twc/vocab/conversion/>

SELECT ?dataset ?actual_source1 ?actual_source2
WHERE {
  GRAPH <http://purl.org/twc/vocab/conversion/MetaDataset> {
    ?dataset foaf:homepage ?details .
  }
  GRAPH <http://logd.tw.rpi.edu/source/twc-rpi-edu/dataset/data-pointer-http-headers/version/2011-Mar-05> {
   ?details   irw:redirectsTo  ?raw1 .
   ?raw1      irw:refersTo    ?download1 .
   ?download1 irw:redirectsTo ?actual_source1 .
  }
  OPTIONAL {
    GRAPH <http://logd.tw.rpi.edu/source/twc-rpi-edu/dataset/data-pointer-http-headers/version/2011-Mar-02> {
      ?details   irw:redirectsTo ?raw2 .
      ?raw2      irw:refersTo    ?download2 .
      ?download2 irw:redirectsTo ?actual_source2 .
    }
  }
}
```
