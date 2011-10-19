see [[Logging]]

```
cr-trim-logs.sh -w
```

```
<http://logd.tw.rpi.edu/source/data-rpi-edu/dataset/research-centers/version/2011-Oct-18> 
  <http://purl.org/twc/vocab/conversion/num_invocation_logs> 93 .
```

### Queries

Number of times the converter has been invoked for each dataset ([results](http://logd.tw.rpi.edu/sparql?query-option=text&query=PREFIX+conversion%3A+%3Chttp%3A%2F%2Fpurl.org%2Ftwc%2Fvocab%2Fconversion%2F%3E%0D%0ASELECT+%3Fs+%3Fcount%0D%0AWHERE+{%0D%0A++GRAPH+%3Chttp%3A%2F%2Flogd.tw.rpi.edu%2Fvocab%2FDataset%3E+{%0D%0A++++%3Fs+conversion%3Anum_invocation_logs+%3Fcount%0D%0A++}%0D%0A}+ORDER+BY+desc%28%3Fcount%29%0D%0A&service-uri=&output=html&callback=&tqx=&tp=)):
```
PREFIX conversion: <http://purl.org/twc/vocab/conversion/>
SELECT DISTINCT(?versioned)
WHERE {
  GRAPH <http://logd.tw.rpi.edu/vocab/Dataset> {
    ?versioned conversion:num_invocation_logs ?count .
  }
} ORDER BY DESC(?count)
```

[495](http://logd.tw.rpi.edu/sparql?query-option=text&query=PREFIX+conversion%3A+%3Chttp%3A%2F%2Fpurl.org%2Ftwc%2Fvocab%2Fconversion%2F%3E%0D%0ASELECT+count%28%3Fversioned%29+as+%3Fcount%0D%0AWHERE+{%0D%0A++GRAPH+%3Chttp%3A%2F%2Flogd.tw.rpi.edu%2Fvocab%2FDataset%3E+{%0D%0A+++++++++++++++%3Fversioned+a+conversion%3AVersionedDataset+.%0D%0A++++OPTIONAL+{+%3Fversioned+conversion%3Anum_invocation_logs+%3Fcount+}%0D%0A++}%0D%0A++filter%28!bound%28%3Fcount%29%29%0D%0A}%0D%0A&service-uri=&output=html&callback=&tqx=&tp=) datasets that do not have the count (conversion needs to be re-run) ([results](http://logd.tw.rpi.edu/sparql?query-option=text&query=PREFIX+conversion%3A+%3Chttp%3A%2F%2Fpurl.org%2Ftwc%2Fvocab%2Fconversion%2F%3E%0D%0ASELECT+%3Fversioned%0D%0AWHERE+{%0D%0A++GRAPH+%3Chttp%3A%2F%2Flogd.tw.rpi.edu%2Fvocab%2FDataset%3E+{%0D%0A+++++++++++++++%3Fversioned+a+conversion%3AVersionedDataset+.%0D%0A++++OPTIONAL+{+%3Fversioned+conversion%3Anum_invocation_logs+%3Fcount+}%0D%0A++}%0D%0A++filter%28!bound%28%3Fcount%29%29%0D%0A}&service-uri=&output=html&callback=&tqx=&tp=)):

```
PREFIX dcterms:    <http://purl.org/dc/terms/>
PREFIX conversion: <http://purl.org/twc/vocab/conversion/>

SELECT ?versioned MAX(?modified) as ?last_modified
WHERE {
  GRAPH <http://logd.tw.rpi.edu/vocab/Dataset> {
               ?versioned a conversion:VersionedDataset .
    OPTIONAL { ?versioned dcterms:modified            ?modified }
    OPTIONAL { ?versioned conversion:num_invocation_logs ?count }
  }
  FILTER(!bound(?count))
} ORDER BY ?last_modified ?versioned
```