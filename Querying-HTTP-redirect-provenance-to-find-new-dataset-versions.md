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