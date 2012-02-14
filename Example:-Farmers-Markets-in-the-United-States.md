<center>csv2rdf4lod-automation is licensed under the [Apache License, Version 2.0](https://github.com/timrdf/csv2rdf4lod-automation/wiki/License)</center>

See [[Examples]].

<center><img src="https://github.com/timrdf/csv2rdf4lod-automation/raw/master/doc/images/tweets-farmers-markets-4383.png" alt="tweets @difrad @alvarograves"/><br></br><img src="https://github.com/timrdf/csv2rdf4lod-automation/raw/master/doc/images/tweets-farmers-markets-4383a.png" alt="tweet @alvarograves"</img></center>

What farmers markets are in [Alabama](http://dbpedia.org/resource/Alabama)? ([results](http://logd.tw.rpi.edu/sparql?query-option=text&query=PREFIX+con%3A++++++++%3Chttp%3A%2F%2Fwww.w3.org%2F2000%2F10%2Fswap%2Fpim%2Fcontact%23%3E%0D%0APREFIX+dcterms%3A++++%3Chttp%3A%2F%2Fpurl.org%2Fdc%2Fterms%2F%3E%0D%0APREFIX+wgs%3A++++++++%3Chttp%3A%2F%2Fwww.w3.org%2F2003%2F01%2Fgeo%2Fwgs84_pos%23%3E%0D%0APREFIX+dbpedia%3A++++%3Chttp%3A%2F%2Fdbpedia.org%2Fresource%2F%3E+%0D%0APREFIX+conversion%3A+%3Chttp%3A%2F%2Fpurl.org%2Ftwc%2Fvocab%2Fconversion%2F%3E%0D%0APREFIX+ds4383_vocab%3A+%3Chttp%3A%2F%2Flogd.tw.rpi.edu%2Fsource%2Fdata-gov%2Fdataset%2F4383%2Fvocab%2F%3E%0D%0A%0D%0ASELECT+*%0D%0AWHERE+{%0D%0A++GRAPH+%3Chttp%3A%2F%2Flogd.tw.rpi.edu%2Fsource%2Fdata-gov%2Fdataset%2F4383%2Fversion%2F2010-Oct-22%3E+{%0D%0A++++%3Fmarket+a+ds4383_vocab%3AFarmersMarket+.%0D%0A++++%3Fmarket+dcterms%3Atitle+%3Ftitle+.%0D%0A++++%3Fmarket+con%3Aaddress+++%3Faddress+.%0D%0A++++%3Fmarket+wgs%3Alat+++++++%3Flat+.%0D%0A++++%3Fmarket+wgs%3Along++++++%3Flong+.%0D%0A%0D%0A++++%3Faddress+a+con%3AAddress+.%0D%0A++++%3Faddress+con%3AstateOrProvince+[+owl%3AsameAs+dbpedia%3AAlabama+]+.%0D%0A++++%3Faddress+con%3Astreet+%3Fstreet+.+%0D%0A++++%3Faddress+con%3Acity+%3Fcity+.%0D%0A++++%3Faddress+con%3Azip+%3Fzip+.%0D%0A++}%0D%0A}%0D%0A&service-uri=&output=html&callback=&tqx=&tp=) from <http://logd.tw.rpi.edu/sparql>):

```
PREFIX con:          <http://www.w3.org/2000/10/swap/pim/contact#>
PREFIX dcterms:      <http://purl.org/dc/terms/>
PREFIX owl:          <http://www.w3.org/2002/07/owl#>
PREFIX wgs:          <http://www.w3.org/2003/01/geo/wgs84_pos#>
PREFIX dbpedia:      <http://dbpedia.org/resource/> 
PREFIX conversion:   <http://purl.org/twc/vocab/conversion/>
PREFIX ds4383_vocab: <http://logd.tw.rpi.edu/source/data-gov/dataset/4383/vocab/>

SELECT *
WHERE {
  GRAPH <http://logd.tw.rpi.edu/source/data-gov/dataset/4383/version/2010-Oct-22> {
    ?market a ds4383_vocab:FarmersMarket .
    ?market dcterms:title ?title .
    ?market con:address   ?address .
    ?market wgs:lat       ?lat .
    ?market wgs:long      ?long .

    ?address a con:Address .
    ?address con:stateOrProvince [ owl:sameAs dbpedia:Alabama ] .
    ?address con:street ?street . 
    ?address con:city   ?city .
    ?address con:zip    ?zip .
  }
}
```

The enhanced layer 1 [TTL dump file](http://logd.tw.rpi.edu/source/data-gov/file/4383/version/2010-Oct-22/conversion/data-gov-4383-2010-Oct-22.e1.ttl.gz) via [csv2rdf4lod](https://github.com/timrdf/csv2rdf4lod-automation/wiki)'s [enhancement parameters](http://logd.tw.rpi.edu/source/data-gov/provenance_file/4383/version/2010-Oct-22/manual/4383.xls.csv.e1.params.ttl).

Provenance for the [xsl](http://logd.tw.rpi.edu/source/data-gov/provenance_file/4383/version/2010-Oct-22/source/4383.xls.pml.ttl), [csv](http://logd.tw.rpi.edu/source/data-gov/provenance_file/4383/version/2010-Oct-22/manual/4383.xls.csv.pml.ttl), and [rdf](http://logd.tw.rpi.edu/source/data-gov/file/4383/version/2010-Oct-22/conversion/data-gov-4383-2010-Oct-22.ttl.gz).

### Query the [[provenance]] to show how long it took to do this.

(still need to stitch this together)

[2011-04-05 02:44:00](http://logd.tw.rpi.edu/sparql?query-option=text&query=PREFIX+dcterms%3A++++%3Chttp%3A%2F%2Fpurl.org%2Fdc%2Fterms%2F%3E%0D%0APREFIX+sd%3A+++++++++%3Chttp%3A%2F%2Fwww.w3.org%2Fns%2Fsparql-service-description%23%3E%0D%0APREFIX+sioc%3A+++++++%3Chttp%3A%2F%2Frdfs.org%2Fsioc%2Fns%23%3E%0D%0APREFIX+pmlj%3A+++++++%3Chttp%3A%2F%2Finference-web.org%2F2.0%2Fpml-justification.owl%23%3E%0D%0APREFIX+hartigprov%3A+%3Chttp%3A%2F%2Fpurl.org%2Fnet%2Fprovenance%2Fns%23%3E%0D%0APREFIX+conversion%3A+%3Chttp%3A%2F%2Fpurl.org%2Ftwc%2Fvocab%2Fconversion%2F%3E%0D%0ASELECT+%3Fperson+%3Fwhen%0D%0AWHERE+{%0D%0A++GRAPH+%3Chttp%3A%2F%2Flogd.tw.rpi.edu%2Fsource%2Fdata-gov%2Fdataset%2F4383%2Fversion%2F2010-Oct-22%3E+{%0D%0A++++[]+pmlj%3AhasConclusion+[+sd%3Aname+%3Chttp%3A%2F%2Flogd.tw.rpi.edu%2Fsource%2Fdata-gov%2Fdataset%2F4383%2Fversion%2F2010-Oct-22%3E+]%3B%0D%0A+++++++pmlj%3AisConsequentOf+%3Finfstep+.%0D%0A++++OPTIONAL+{+%3Finfstep+hartigprov%3AinvolvedActor+%3Fuser+++}%0D%0A++++OPTIONAL+{+%3Finfstep+dcterms%3Adate+++++++++++++%3Fwhen+++}%0D%0A++++OPTIONAL+{+%3Fuser++++sioc%3Aaccount_of++++++++++%3Fperson+}%0D%0A++}%0D%0A}+ORDER+BY+DESC%28%3Fwhen%29%0D%0A&service-uri=&output=html&callback=&tqx=&tp=) - `2011-04-05T02:22:48-04:00` = less than **22 minutes**.

Publishing full dataset (with enhancement layer 1):

```
PREFIX dcterms:    <http://purl.org/dc/terms/>
PREFIX sd:         <http://www.w3.org/ns/sparql-service-description#>
PREFIX sioc:       <http://rdfs.org/sioc/ns#>
PREFIX pmlj:       <http://inference-web.org/2.0/pml-justification.owl#>
PREFIX hartigprov: <http://purl.org/net/provenance/ns#>
PREFIX conversion: <http://purl.org/twc/vocab/conversion/>
SELECT ?person ?when
WHERE {
  GRAPH <http://logd.tw.rpi.edu/source/data-gov/dataset/4383/version/2010-Oct-22> {
    [] pmlj:hasConclusion [ sd:name <http://logd.tw.rpi.edu/source/data-gov/dataset/4383/version/2010-Oct-22> ];
       pmlj:isConsequentOf ?infstep .
    OPTIONAL { ?infstep hartigprov:involvedActor ?user   }
    OPTIONAL { ?infstep dcterms:date             ?when   }
    OPTIONAL { ?user    sioc:account_of          ?person }
  }
} ORDER BY DESC(?when)
```

File retrieval:

```
<sourceUsage_d7c1aa8c-3162-4b7d-a76e-a39804ba5e85_content>
   a pmlp:SourceUsage;   
   pmlp:hasSource        <http://www.ams.usda.gov/AMSv1.0/getfile?dDocName=STELPRDC5087258>;
   pmlp:hasUsageDateTime "2011-04-05T02:22:48-04:00"^^xsd:dateTime;
.

<wasControlledBy_d7c1aa8c-3162-4b7d-a76e-a39804ba5e85_content>
   a oprov:WasControlledBy;
   oprov:cause  <http://tw.rpi.edu/web/inside/machine/sam#lebot>;
   oprov:effect <inferenceStep_d7c1aa8c-3162-4b7d-a76e-a39804ba5e85_content>;
   oprov:endTime "2011-04-05T02:22:48-04:00"^^xsd:dateTime;
```
