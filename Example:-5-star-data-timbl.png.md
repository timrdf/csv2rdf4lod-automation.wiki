<center>csv2rdf4lod-automation is licensed under the [Apache License, Version 2.0](https://github.com/timrdf/csv2rdf4lod-automation/wiki/License)</center>

[Tim Berners-Lee](http://www.w3.org/People/Berners-Lee/card#i) uses a 5-star rating system to describe the transition from traditional data representations to Linked Data.

The ratings of his system are enumerated in a variety of places on the web, including:

* The original <http://www.w3.org/DesignIssues/LinkedData.html>
* [Tim Finin](http://data.semanticweb.org/person/tim-finin) was one of the first to [blog about it](http://my.umbc.edu/news/4146), but this page is occasionally updated and does not reflect the original message.
* DERI's [5-star badges](http://lab.linkeddata.deri.ie/2010/lod-badges/), mentioned by UMBC.
* [Tom Heath](http://data.semanticweb.org/person/tom-heath) and [Christian Bizer](http://data.semanticweb.org/person/christian-bizer)'s book, [Linked Data: Evolving the Web into a Global Data Space](http://linkeddatabook.com/editions/1.0/).
* [TBL](http://www.w3.org/People/Berners-Lee/card#i)'s [Gov 2.0 Expo 2010 - "bag of chips" vocab reuse](http://www.youtube.com/watch?v=ga1aSJXCFe0)
* Ed Summers reflects upon TBL's Gov 2.0 "bag of chips" [on his blog](http://inkdroid.org/journal/2010/06/04/the-5-stars-of-open-linked-data/)
* <http://lab.linkeddata.deri.ie/2010/star-scheme-by-example/>

### Are the Linked Data principles available as Linked Data?

It is ironic that this fundamental aspect of the Linked Data is not available as Linked Data. We aim to resolve that problem by using it as an example for how to use [csv2rdf4lod-automation](https://github.com/timrdf/csv2rdf4lod-automation/wiki).

The following content is featured at <http://my.umbc.edu/news/4146>:

<a href="http://ebiquity.umbc.edu/blogger/wp-content/uploads/2010/12/5-star-data-timbl-e1293294319499.png"><img src="http://ebiquity.umbc.edu/blogger/wp-content/uploads/2010/12/5-star-data-timbl.png" alt="5 star rating for linked data"/></a>

Sadly, the content earns a mere "2-star" Linked Data rating (it is an *image scan of a table*).

Let's fix it, and get this important information into Linked Data!

__Step 1:__ Cache the original data source.

```
pcurl.sh http://ebiquity.umbc.edu/blogger/wp-content/uploads/2010/12/5-star-data-timbl-e1293294319499.png
```

__Step 2:__ Transcribe it into *machine-readable structured data*.

(first, a [Google Spreadsheet](https://spreadsheets.google.com/ccc?hl=en&key=tO0FEKaui02L9vAXsAZcZ8A&hl=en#gid=0) - by typing like a monkey)

(next, [a CSV](http://logd.tw.rpi.edu/source/ebiquity-umbc-edu/provenance_file/from-tables-to-5-star-linked-data/version/2011-Mar-08/source/5-star-data-timbl.csv))

```
pcurl.sh 'http://spreadsheets.google.com/tq?tqx=out:csv&tq=select%20*&key=tO0FEKaui02L9vAXsAZcZ8A' -n 5-star-data-timbl -e csv
```

__Step 3:__ Create an RDF encoding using the (brain-dead) verbatim interpretation:

```
cr-create-convert-sh.sh -w source/5-star-data-timbl.csv
./convert-from-tables-to-5-star-linked-data.sh
```

__Step 4:__ Specify interpretation parameters for a clean, enhanced interpretation:

Check out the conversion parameters [in this github repository](https://github.com/timrdf/csv2rdf4lod-automation/blob/master/doc/examples/source/ebiquity-umbc-edu/from-tables-to-5-star-linked-data/version/2011-Mar-08/manual/5-star-data-timbl.csv.e1.params.ttl).

__Step 5:__ Create a clean, enhanced interpretation:

```
./convert-from-tables-to-5-star-linked-data.sh
```

__Step 6:__ Load [the void:dataDump](http://logd.tw.rpi.edu/source/ebiquity-umbc-edu/file/from-tables-to-5-star-linked-data/version/2011-Mar-08/conversion/ebiquity-umbc-edu-from-tables-to-5-star-linked-data-2011-Mar-08.e1.sample.ttl) into [a SPARQL endpoint](http://logd.tw.rpi.edu/sparql):

```
publish/bin/virtuoso-load-ebiquity-umbc-edu-from-tables-to-5-star-linked-data-2011-Mar-08.sh
```

__Step 7:__ [Make sure](http://validator.linkeddata.org/vapour?vocabUri=http%3A%2F%2Flogd.tw.rpi.edu%2Fsource%2Febiquity-umbc-edu%2Fdataset%2Ffrom-tables-to-5-star-linked-data%2Fversion%2F2011-Mar-08%2Frule_rating_2&classUri=http%3A%2F%2F&propertyUri=http%3A%2F%2F&instanceUri=http%3A%2F%2F&defaultResponse=dontmind&userAgent=vapour.sourceforge.net) the URIs are dereferencable with [HTTP 303](http://httpstat.us/303) redirects:

Dereference <http://logd.tw.rpi.edu/source/ebiquity-umbc-edu/dataset/from-tables-to-5-star-linked-data/version/2011-Mar-08/rule_rating_2>, then dereference <http://logd.tw.rpi.edu/source/ebiquity-umbc-edu/dataset/from-tables-to-5-star-linked-data/version/2011-Mar-08/rule/rule_2>.

__Step 8:__ Query [the SPARQL endpoint](http://logd.tw.rpi.edu/sparql):

([results](http://logd.tw.rpi.edu/sparql?query-option=text&query=PREFIX+dcterms%3A++++%3Chttp%3A%2F%2Fpurl.org%2Fdc%2Fterms%2F%3E%0D%0APREFIX+conversion%3A+%3Chttp%3A%2F%2Fpurl.org%2Ftwc%2Fvocab%2Fconversion%2F%3E%0D%0APREFIX+e1%3A+%3Chttp%3A%2F%2Flogd.tw.rpi.edu%2Fsource%2Febiquity-umbc-edu%2Fdataset%2Ffrom-tables-to-5-star-linked-data%2Fvocab%2Fenhancement%2F1%2F%3E%0D%0A%0D%0ASELECT+%3Frating+%3Fdescription%0D%0AWHERE+{%0D%0A++GRAPH+%0D%0A++%3Chttp%3A%2F%2Flogd.tw.rpi.edu%2Fsource%2Febiquity-umbc-edu%2Fdataset%2Ffrom-tables-to-5-star-linked-data%2Fversion%2F2011-Mar-08%3E+{%0D%0A++++%3Frule_rating+e1%3Arule+[+dcterms%3Adescription+%3Fdescription+]%3B%0D%0A+++++++++++++++++e1%3Arating+%3Frating+.%0D%0A++++++++++++++++%0D%0A++}%0D%0A}+order+by+%3Frating%0D%0A&service-uri=&output=html&callback=&tqx=&tp=)):

```
PREFIX dcterms:    <http://purl.org/dc/terms/>
PREFIX conversion: <http://purl.org/twc/vocab/conversion/>
PREFIX e1: 
<http://logd.tw.rpi.edu/source/ebiquity-umbc-edu/dataset/from-tables-to-5-star-linked-data/vocab/enhancement/1/>

SELECT ?rating ?description
WHERE {
  GRAPH 
  <http://logd.tw.rpi.edu/source/ebiquity-umbc-edu/dataset/from-tables-to-5-star-linked-data/version/2011-Mar-08> {
    ?rule_rating e1:rule [ dcterms:description ?description ];
                 e1:rating ?rating .
                
  }
} order by ?rating
```

### Acknowledgments

* J.W. Marriott and their beautiful hotel
* [Joanne Luciano](http://tw.rpi.edu/web/person/JoanneLuciano) wants her foaf URI here, but her document is currently a foaf:Person!

### Another source!

<a href="http://images4.cpcache.com/product/480759174v0_480x480_Back.jpg"><img src="http://images4.cpcache.com/product/480759174v0_480x480_Back.jpg" alt="Mug featuring TBL's 5-star Linked Data ratings" width="30%"/></a>

([results](http://logd.tw.rpi.edu/sparql?query-option=text&query=PREFIX+dcterms%3A++++++++%3Chttp%3A%2F%2Fpurl.org%2Fdc%2Fterms%2F%3E%0D%0APREFIX+ebiquity_vocab%3A+%3Chttp%3A%2F%2Flogd.tw.rpi.edu%2Fsource%2Febiquity-umbc-edu%2Fdataset%2Ffrom-tables-to-5-star-linked-data%2Fvocab%2F%3E%0D%0APREFIX+e1%3A+++++++++++++%3Chttp%3A%2F%2Flogd.tw.rpi.edu%2Fsource%2Febiquity-umbc-edu%2Fdataset%2Ffrom-tables-to-5-star-linked-data%2Fvocab%2Fenhancement%2F1%2F%3E%0D%0A%0D%0ASELECT+%3Frating+%3Fdescription+%3Fterse%0D%0AWHERE+{%0D%0A+++GRAPH+%3Chttp%3A%2F%2Flogd.tw.rpi.edu%2Fsource%2Febiquity-umbc-edu%2Fdataset%2Ffrom-tables-to-5-star-linked-data%2Fversion%2F2011-Mar-08%3E+{%0D%0A++++++[]+e1%3Arule+[+dcterms%3Adescription+%3Fdescription+]%3B%0D%0A+++++++++e1%3Arating+%3Frating+.%0D%0A+++}%0D%0A+++GRAPH+%3Chttp%3A%2F%2Flogd.tw.rpi.edu%2Fsource%2Fcafepress-com%2Fdataset%2Fw3c-shop-480759174%2Fversion%2F2011-Mar-08%3E+{%0D%0A++++++[]+e1%3Arule+[+dcterms%3Adescription+%3Fterse+]%3B%0D%0A+++++++++e1%3Arating+%3Frating+.%0D%0A+++}%0D%0A}+order+by+%3Frating+desc%28%3Fdescription%29+desc%28%3Fterse%29&service-uri=&output=html&callback=&tqx=&tp=)):

```
PREFIX dcterms:        
<http://purl.org/dc/terms/>
PREFIX ebiquity_vocab: 
<http://logd.tw.rpi.edu/source/ebiquity-umbc-edu/dataset/from-tables-to-5-star-linked-data/vocab/>
PREFIX e1:             
<http://logd.tw.rpi.edu/source/ebiquity-umbc-edu/dataset/from-tables-to-5-star-linked-data/vocab/enhancement/1/>

SELECT ?rating ?description ?terse
WHERE {
   GRAPH <http://logd.tw.rpi.edu/source/ebiquity-umbc-edu/dataset/from-tables-to-5-star-linked-data/version/2011-Mar-08> {
      [] e1:rule [ dcterms:description ?description ];
         e1:rating ?rating .
   }
   GRAPH <http://logd.tw.rpi.edu/source/cafepress-com/dataset/w3c-shop-480759174/version/2011-Mar-08> {
      [] e1:rule [ dcterms:description ?terse ];
         e1:rating ?rating .
   }
} order by ?rating desc(?description) desc(?terse)
```

### Notes

_@cygri - Indirectly, with [dcat](http://www.w3.org/egov/wiki/Data_Catalog_Vocabulary). You can state license and available formats. For the star #5 you can use [VoID](http://www.w3.org/TR/void/) to state what it's linking to_

### See also

* [[Examples]] of using csv2rdf4lod-automation to convert other third-party data sources to RDF.
