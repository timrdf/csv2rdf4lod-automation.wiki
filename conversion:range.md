<center>csv2rdf4lod-automation is licensed under the [Apache License, Version 2.0](https://github.com/timrdf/csv2rdf4lod-automation/wiki/License)</center>

See [[conversion:Enhancement]].

### Resource range

[[conversion:range rdfs:Resource]] ([how many times used in LOGD?](http://logd.tw.rpi.edu/sparql?query-option=text&query=PREFIX+rdfs%3A+++++++%3Chttp%3A%2F%2Fwww.w3.org%2F2000%2F01%2Frdf-schema%23%3E%0D%0APREFIX+conversion%3A+%3Chttp%3A%2F%2Fpurl.org%2Ftwc%2Fvocab%2Fconversion%2F%3E%0D%0A%0D%0ASELECT+distinct+%3Fdataset%0D%0AWHERE+{%0D%0A++GRAPH+%3Chttp%3A%2F%2Fpurl.org%2Ftwc%2Fvocab%2Fconversion%2FConversionProcess%3E+{%0D%0A++++%3Fdataset+a+void%3ADataset%3B%0D%0A++++++conversion%3Aconversion_process+[%0D%0A++++++++conversion%3Aenhance+[%0D%0A+++++++++++conversion%3Arange+rdfs%3AResource%3B%0D%0A++++++++]%3B%0D%0A++++++]%0D%0A++++.%0D%0A++}%0D%0A}&service-uri=&output=html&callback=&tqx=&tp=)) will promote the cell value to a URI.

### Literal ranges

[[conversion:range rdfs:Literal]] will keep the cell value as a literal, but it can be typed with the following:

* xsd:decimal ([how many times used in LOGD?](http://logd.tw.rpi.edu/sparql?query-option=text&query=PREFIX+rdfs%3A+++++++%3Chttp%3A%2F%2Fwww.w3.org%2F2000%2F01%2Frdf-schema%23%3E%0D%0APREFIX+xsd%3A++++++++%3Chttp%3A%2F%2Fwww.w3.org%2F2001%2FXMLSchema%23%3E%0D%0APREFIX+conversion%3A+%3Chttp%3A%2F%2Fpurl.org%2Ftwc%2Fvocab%2Fconversion%2F%3E%0D%0A%0D%0ASELECT+distinct+%3Fdataset%0D%0AWHERE+{%0D%0A++GRAPH+%3Chttp%3A%2F%2Fpurl.org%2Ftwc%2Fvocab%2Fconversion%2FConversionProcess%3E+{%0D%0A++++%3Fdataset+a+void%3ADataset%3B%0D%0A++++++conversion%3Aconversion_process+[%0D%0A++++++++conversion%3Aenhance+[%0D%0A+++++++++++conversion%3Arange+xsd%3Adecimal%3B%0D%0A++++++++]%3B%0D%0A++++++]%0D%0A++++.%0D%0A++}%0D%0A}&service-uri=&output=html&callback=&tqx=&tp=) ([wgs as strings?](http://www.w3.org/2003/01/geo/#vocabulary))

* xsd:double [is NOT recognized](https://github.com/timrdf/csv2rdf4lod-automation/issues/98) because xsd:decimal is more general and is recommended best practice.

* xsd:integer [how many times used in LOGD?](http://logd.tw.rpi.edu/sparql?query-option=text&query=PREFIX+rdfs%3A+++++++%3Chttp%3A%2F%2Fwww.w3.org%2F2000%2F01%2Frdf-schema%23%3E%0D%0APREFIX+xsd%3A++++++++%3Chttp%3A%2F%2Fwww.w3.org%2F2001%2FXMLSchema%23%3E%0D%0APREFIX+conversion%3A+%3Chttp%3A%2F%2Fpurl.org%2Ftwc%2Fvocab%2Fconversion%2F%3E%0D%0A%0D%0ASELECT+distinct+%3Fdataset%0D%0AWHERE+{%0D%0A++GRAPH+%3Chttp%3A%2F%2Fpurl.org%2Ftwc%2Fvocab%2Fconversion%2FConversionProcess%3E+{%0D%0A++++%3Fdataset+a+void%3ADataset%3B%0D%0A++++++conversion%3Aconversion_process+[%0D%0A++++++++conversion%3Aenhance+[%0D%0A+++++++++++conversion%3Arange+xsd%3Ainteger%3B%0D%0A++++++++]%3B%0D%0A++++++]%0D%0A++++.%0D%0A++}%0D%0A}&service-uri=&output=html&callback=&tqx=&tp=)

* xsd:dateTime [how many times used in LOGD?](http://logd.tw.rpi.edu/sparql?query-option=text&query=PREFIX+rdfs%3A+++++++%3Chttp%3A%2F%2Fwww.w3.org%2F2000%2F01%2Frdf-schema%23%3E%0D%0APREFIX+xsd%3A++++++++%3Chttp%3A%2F%2Fwww.w3.org%2F2001%2FXMLSchema%23%3E%0D%0APREFIX+conversion%3A+%3Chttp%3A%2F%2Fpurl.org%2Ftwc%2Fvocab%2Fconversion%2F%3E%0D%0A%0D%0ASELECT+distinct+%3Fdataset%0D%0AWHERE+{%0D%0A++GRAPH+%3Chttp%3A%2F%2Fpurl.org%2Ftwc%2Fvocab%2Fconversion%2FConversionProcess%3E+{%0D%0A++++%3Fdataset+a+void%3ADataset%3B%0D%0A++++++conversion%3Aconversion_process+[%0D%0A++++++++conversion%3Aenhance+[%0D%0A+++++++++++conversion%3Arange+xsd%3AdateTime%3B%0D%0A++++++++]%3B%0D%0A++++++]%0D%0A++++.%0D%0A++}%0D%0A}&service-uri=&output=html&callback=&tqx=&tp=) (see also [[conversion:datetime_pattern]])

* __xsd:date__ ([how many times used in LOGD?](http://logd.tw.rpi.edu/sparql?query-option=text&query=PREFIX+rdfs%3A+++++++%3Chttp%3A%2F%2Fwww.w3.org%2F2000%2F01%2Frdf-schema%23%3E%0D%0APREFIX+xsd%3A++++++++%3Chttp%3A%2F%2Fwww.w3.org%2F2001%2FXMLSchema%23%3E%0D%0APREFIX+conversion%3A+%3Chttp%3A%2F%2Fpurl.org%2Ftwc%2Fvocab%2Fconversion%2F%3E%0D%0A%0D%0ASELECT+distinct+%3Fenhancement%0D%0AWHERE+{%0D%0A++GRAPH+%3Chttp%3A%2F%2Fpurl.org%2Ftwc%2Fvocab%2Fconversion%2FConversionProcess%3E+{%0D%0A++++%3Fdataset+a+void%3ADataset%3B%0D%0A++++++conversion%3Aconversion_process+[%0D%0A++++++++conversion%3Aenhance+%3Fenhancement%0D%0A++++++]%0D%0A++++.%0D%0A++++%3Fenhancement+conversion%3Arange+xsd%3Adate+.%0D%0A++}%0D%0A}&service-uri=&output=html&callback=&tqx=&tp=) within [7 dataset versions](http://logd.tw.rpi.edu/sparql?query-option=text&query=PREFIX+rdfs%3A+++++++%3Chttp%3A%2F%2Fwww.w3.org%2F2000%2F01%2Frdf-schema%23%3E%0D%0APREFIX+xsd%3A++++++++%3Chttp%3A%2F%2Fwww.w3.org%2F2001%2FXMLSchema%23%3E%0D%0APREFIX+conversion%3A+%3Chttp%3A%2F%2Fpurl.org%2Ftwc%2Fvocab%2Fconversion%2F%3E%0D%0A%0D%0ASELECT+distinct+%3Fdataset%0D%0AWHERE+{%0D%0A++GRAPH+%3Chttp%3A%2F%2Fpurl.org%2Ftwc%2Fvocab%2Fconversion%2FConversionProcess%3E+{%0D%0A++++%3Fdataset+a+void%3ADataset%3B%0D%0A++++++conversion%3Aconversion_process+[%0D%0A++++++++conversion%3Aenhance+%3Fenhancement%0D%0A++++++]%0D%0A++++.%0D%0A++++%3Fenhancement+conversion%3Arange+xsd%3Adate+.%0D%0A++}%0D%0A}&service-uri=&output=html&callback=&tqx=&tp=)) (see also [[conversion:date_pattern]])

    * (please use [[conversion:equivalent_property]] or [[conversion:subproperty_of]] dcterms:date so more people can find and understand your new date value).

* __xsd:gYear__ ([how many times used in LOGD?](http://logd.tw.rpi.edu/sparql?query-option=text&query=PREFIX+rdfs%3A+++++++%3Chttp%3A%2F%2Fwww.w3.org%2F2000%2F01%2Frdf-schema%23%3E%0D%0APREFIX+xsd%3A++++++++%3Chttp%3A%2F%2Fwww.w3.org%2F2001%2FXMLSchema%23%3E%0D%0APREFIX+conversion%3A+%3Chttp%3A%2F%2Fpurl.org%2Ftwc%2Fvocab%2Fconversion%2F%3E%0D%0A%0D%0ASELECT+distinct+%3Fenhancement%0D%0AWHERE+{%0D%0A++GRAPH+%3Chttp%3A%2F%2Fpurl.org%2Ftwc%2Fvocab%2Fconversion%2FConversionProcess%3E+{%0D%0A++++%3Fdataset+a+void%3ADataset%3B%0D%0A++++++conversion%3Aconversion_process+[%0D%0A++++++++conversion%3Aenhance+%3Fenhancement%0D%0A++++++]%0D%0A++++.%0D%0A++++%3Fenhancement+conversion%3Arange+xsd%3AgYear+.%0D%0A++}%0D%0A}&service-uri=&output=html&callback=&tqx=&tp=) within [4 dataset versions](http://logd.tw.rpi.edu/sparql?query-option=text&query=PREFIX+rdfs%3A+++++++%3Chttp%3A%2F%2Fwww.w3.org%2F2000%2F01%2Frdf-schema%23%3E%0D%0APREFIX+xsd%3A++++++++%3Chttp%3A%2F%2Fwww.w3.org%2F2001%2FXMLSchema%23%3E%0D%0APREFIX+conversion%3A+%3Chttp%3A%2F%2Fpurl.org%2Ftwc%2Fvocab%2Fconversion%2F%3E%0D%0A%0D%0ASELECT+distinct+%3Fdataset%0D%0AWHERE+{%0D%0A++GRAPH+%3Chttp%3A%2F%2Fpurl.org%2Ftwc%2Fvocab%2Fconversion%2FConversionProcess%3E+{%0D%0A++++%3Fdataset+a+void%3ADataset%3B%0D%0A++++++conversion%3Aconversion_process+[%0D%0A++++++++conversion%3Aenhance+%3Fenhancement%0D%0A++++++]%0D%0A++++.%0D%0A++++%3Fenhancement+conversion%3Arange+xsd%3AgYear+.%0D%0A++}%0D%0A}&service-uri=&output=html&callback=&tqx=&tp=))

```
    PREFIX rdfs:       <http://www.w3.org/2000/01/rdf-schema#>
    PREFIX xsd:        <http://www.w3.org/2001/XMLSchema#>
    PREFIX conversion: <http://purl.org/twc/vocab/conversion/>

    SELECT count(distinct ?enhancement) as ?count
    WHERE {
      GRAPH <http://purl.org/twc/vocab/conversion/ConversionProcess> {
        ?dataset a void:Dataset;
          conversion:conversion_process [
            conversion:enhance ?enhancement
          ]
        .
        ?enhancement conversion:range xsd:date .
      }
    }
```
