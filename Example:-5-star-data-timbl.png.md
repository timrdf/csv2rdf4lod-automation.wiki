The following content is featured at <http://my.umbc.edu/news/4146>:

<img src="http://ebiquity.umbc.edu/blogger/wp-content/uploads/2010/12/5-star-data-timbl.png" alt="5 star rating for linked data"/>

Unfortunately, the content deserves a "1-star" Linked Data rating (it is an *image scan of a table*).

Let's fix it, and get this important information into Linked Data!

__Step 1:__ Cache the original data source.

```
pcurl.sh http://ebiquity.umbc.edu/blogger/wp-content/uploads/2010/12/5-star-data-timbl-e1293294319499.png
```

__Step 2:__ Transcribe it into *machine-readable structured data*.

(first, a Google Spreadsheet)

<https://spreadsheets.google.com/ccc?hl=en&key=tO0FEKaui02L9vAXsAZcZ8A&hl=en#gid=0>

(next, a CSV)

```
pcurl.sh 'http://spreadsheets.google.com/tq?tqx=out:csv&tq=select%20*&key=tO0FEKaui02L9vAXsAZcZ8A' -n 5-star-data-timbl -e csv
```


```
PREFIX dcterms:    <http://purl.org/dc/terms/>
PREFIX conversion: <http://purl.org/twc/vocab/conversion/>
PREFIX e1:         <http://logd.tw.rpi.edu/source/umbc-edu/dataset/from-tables-to-5-star-linked-data/vocab/enhancement/1/>

SELECT ?rating ?description
WHERE {
  GRAPH <http://logd.tw.rpi.edu/source/umbc-edu/dataset/from-tables-to-5-star-linked-data/version/2011-Mar-08> {
    ?rule_rating e1:rule [ dcterms:description ?description ];
                 e1:rating ?rating .
  }
} order by ?rating
```