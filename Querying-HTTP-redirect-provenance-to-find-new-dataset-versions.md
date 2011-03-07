Find the latest two versions of the [HTTP redirect crawls](<http://logd.tw.rpi.edu/source/twc-rpi-edu/dataset/data-pointer-http-headers>):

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