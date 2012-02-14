<center>csv2rdf4lod-automation is licensed under the [Apache License, Version 2.0](https://github.com/timrdf/csv2rdf4lod-automation/wiki/License)</center>

See [[Examples]].

([results](http://logd.tw.rpi.edu/sparql?query-option=text&query=prefix+muo%3A++++++++%3Chttp%3A%2F%2Fpurl.oclc.org%2FNET%2Fmuo%2Fmuo%23%3E%0D%0Aprefix+base_vocab%3A+%3Chttp%3A%2F%2Flogd.tw.rpi.edu%2Fvocab%2F%3E%0D%0Aprefix+rdf%3A++++++++%3Chttp%3A%2F%2Fwww.w3.org%2F1999%2F02%2F22-rdf-syntax-ns%23%3E%0D%0A%0D%0Aselect+%3Fprovider+%3Fquantity+%3Funits+%3Frecipient+%3Fpurpose%0D%0Awhere+{%0D%0A++graph+%3Chttp%3A%2F%2Flogd.tw.rpi.edu%2Fsource%2Fdata-gov%2Fdataset%2F1554%2Fversion%2F2011-Jan-12%3E+{%0D%0A++++%3Faid+%0D%0A++++++a++++++++++++++++++++base_vocab%3ATransaction+%3B%0D%0A++++++base_vocab%3Aprovider++%3Fprovider+%3B%0D%0A++++++rdf%3Avalue++++++++++++%3Fquantity%3B%0D%0A++++++muo%3AmeasuredIn+++++++%3Funits%3B%0D%0A++++++base_vocab%3Arecipient+%3Frecipient%3B%0D%0A++++++base_vocab%3Apurpose+++%3Fpurpose%0D%0A++}%0D%0A}&service-uri=&output=html&callback=&tqx=&tp=)):
```
prefix rdf:        <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
prefix muo:        <http://purl.oclc.org/NET/muo/muo#>
prefix base_vocab: <http://logd.tw.rpi.edu/vocab/>

select ?provider ?quantity ?units ?recipient ?purpose
where {
  graph <http://logd.tw.rpi.edu/source/data-gov/dataset/1554/version/2011-Jan-12> {
    ?aid 
      a                    base_vocab:Transaction ;
      base_vocab:provider  ?provider ;
      rdf:value            ?quantity;
      muo:measuredIn       ?units;
      base_vocab:recipient ?recipient;
      base_vocab:purpose   ?purpose
  }
}
```


[results](http://logd.tw.rpi.edu/sparql?query-option=text&query=prefix+rdf%3A++++++++%3Chttp%3A%2F%2Fwww.w3.org%2F1999%2F02%2F22-rdf-syntax-ns%23%3E%0D%0Aprefix+muo%3A++++++++%3Chttp%3A%2F%2Fpurl.oclc.org%2FNET%2Fmuo%2Fmuo%23%3E%0D%0Aprefix+base_vocab%3A+%3Chttp%3A%2F%2Flogd.tw.rpi.edu%2Fvocab%2F%3E%0D%0A%0D%0Aselect+%3Fprovider+%3Fquantity+%3Funits+%3Frecipient+%3Fpurpose%0D%0Awhere+{%0D%0A++graph+%3Chttp%3A%2F%2Flogd.tw.rpi.edu%2Fsource%2Fdfid-gov-uk%2Fdataset%2Fstatistics-on-international-development-2009%2Fversion%2F2009-Nov-10%3E+{%0D%0A++++%3Faid+%0D%0A++++++a++++++++++++++++++++base_vocab%3ATransaction+%3B%0D%0A++++++base_vocab%3Aprovider++%3Fprovider+%3B%0D%0A++++++rdf%3Avalue++++++++++++%3Fquantity%3B%0D%0A++++++muo%3AmeasuredIn+++++++%3Funits%3B%0D%0A++++++base_vocab%3Arecipient+%3Frecipient%3B%0D%0A++++++base_vocab%3Apurpose+++%3Fpurpose%0D%0A++}%0D%0A}&service-uri=&output=html&callback=&tqx=&tp=) of same query above, but with graph `http://logd.tw.rpi.edu/source/dfid-gov-uk/dataset/statistics-on-international-development-2009/version/2009-Nov-10`

[results - as csv](http://bitly.com/vis-theory-us-uk-eg-1):

```
prefix rdf:        <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
prefix owl:        <http://www.w3.org/2002/07/owl#>
prefix dcterms:    <http://purl.org/dc/terms/>
prefix muo:        <http://purl.oclc.org/NET/muo/muo#>
prefix base_vocab: <http://logd.tw.rpi.edu/vocab/>

select ?provider ?quantity ?units ?recipient ?time ?purpose ?dataset

where {
  { graph <http://logd.tw.rpi.edu/source/dfid-gov-uk/dataset/statistics-on-international-development-2009/version/2009-Nov-10> {
    ?aid 
      a                      base_vocab:Transaction ;
      base_vocab:provider    ?provider ;
      rdf:value              ?quantity;
      muo:measuredIn         ?units;
      base_vocab:recipient   [ owl:sameAs ?recipient ];
      dcterms:temporal       ?time;
      base_vocab:purpose     ?purpose;
      dcterms:isReferencedBy ?dataset
  }
  } union {
  graph <http://logd.tw.rpi.edu/source/data-gov/dataset/1554/version/2011-Jan-12> {
    ?aid 
      a                      base_vocab:Transaction ;
      base_vocab:provider    ?provider ;
      rdf:value              ?quantity;
      muo:measuredIn         ?units;
      base_vocab:recipient   [ owl:sameAs ?recipient ];
      dcterms:temporal       ?time;
      base_vocab:purpose     ?purpose;
      dcterms:isReferencedBy ?dataset
  } }
}
```
