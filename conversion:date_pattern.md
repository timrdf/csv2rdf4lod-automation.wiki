<center>csv2rdf4lod-automation is licensed under the [Apache License, Version 2.0](https://github.com/timrdf/csv2rdf4lod-automation/wiki/License)</center>

See [[conversion:Enhancement]]. See also [[conversion:datetime_pattern]].


Patterns are now processed with [Joda time](http://joda-time.sourceforge.net/apidocs/org/joda/time/format/DateTimeFormat.html).



conversion:date_pattern specifies how to parse a cell's literal value into a date. The pattern is specified by Java's [date patterns](http://download.oracle.com/javase/6/docs/api/java/text/SimpleDateFormat.html). This only has effect when [[conversion:range]] is xsd:date.

### Step 1: Change the conversion:range to xsd:date

```
  conversion:enhance [
     ov:csvCol         4;
     ov:csvHeader     "Completion_Date";
     conversion:label "Completion_Date";
     conversion:comment "";
     conversion:range  xsd:date;
  ];
```

If you run the conversion without following Step 2 (below), you will see something like this in the stderr log:

```
bash-3.2$ ./convert-uk-offshore-oil-wells.sh 
...
DATE FAILED: "1989-10-02" !~ 0 patterns @ :thing_2 :completion_date
...
```

This is telling you that the string did not match any of the zero patterns provided. So let's add some patterns!

### Step 2: Add the conversion:pattern

This tells the converter how to parse the date.

```
  conversion:enhance [
     ov:csvCol         4;
     ov:csvHeader     "Completion_Date";
     conversion:label "Completion_Date";
     conversion:comment "";
     conversion:eg           "1989-10-02";
     conversion:pattern "yyyy-MM-dd";
     conversion:range  xsd:date;
  ];
```


Patterns should be specified using Java's SimpleDateFormat, whose table of variables is reproduced here:

<a href="http://download.oracle.com/javase/6/docs/api/java/text/SimpleDateFormat.html"><img src="https://github.com/timrdf/csv2rdf4lod-automation/raw/master/doc/images/java-SimpleDateFormat-table.png" alt="snapshot of Java's SimpleDateFormat patterns"/></a>

### What patterns have been used in the wild?

[results](http://logd.tw.rpi.edu/sparql?query-option=text&query=PREFIX+rdfs%3A+++++++%3Chttp%3A%2F%2Fwww.w3.org%2F2000%2F01%2Frdf-schema%23%3E%0D%0APREFIX+xsd%3A++++++++%3Chttp%3A%2F%2Fwww.w3.org%2F2001%2FXMLSchema%23%3E%0D%0APREFIX+conversion%3A+%3Chttp%3A%2F%2Fpurl.org%2Ftwc%2Fvocab%2Fconversion%2F%3E%0D%0A%0D%0ASELECT+distinct+%3Fpattern%0D%0AWHERE+{%0D%0A++GRAPH+%3Chttp%3A%2F%2Fpurl.org%2Ftwc%2Fvocab%2Fconversion%2FConversionProcess%3E+{%0D%0A++++%3Fenhancement+conversion%3Adate_pattern+%3Fpattern+.%0D%0A++}%0D%0A}%0D%0A&service-uri=&output=html&callback=&tqx=&tp=)

```
PREFIX rdfs:       <http://www.w3.org/2000/01/rdf-schema#>
PREFIX xsd:        <http://www.w3.org/2001/XMLSchema#>
PREFIX conversion: <http://purl.org/twc/vocab/conversion/>

SELECT distinct ?pattern
WHERE {
  GRAPH <http://purl.org/twc/vocab/conversion/ConversionProcess> {
    ?enhancement conversion:pattern ?pattern .
  }
}
```

### What datasets use this enhancement?

[45](http://logd.tw.rpi.edu/sparql?query-option=text&query=PREFIX+rdfs%3A+++++++%3Chttp%3A%2F%2Fwww.w3.org%2F2000%2F01%2Frdf-schema%23%3E%0D%0APREFIX+xsd%3A++++++++%3Chttp%3A%2F%2Fwww.w3.org%2F2001%2FXMLSchema%23%3E%0D%0APREFIX+conversion%3A+%3Chttp%3A%2F%2Fpurl.org%2Ftwc%2Fvocab%2Fconversion%2F%3E%0D%0A%0D%0ASELECT+count%28distinct+%3Fenhancement%29+as+%3Fcount%0D%0AWHERE+{%0D%0A++GRAPH+%3Chttp%3A%2F%2Fpurl.org%2Ftwc%2Fvocab%2Fconversion%2FConversionProcess%3E+{%0D%0A++++%3Fdataset+a+void%3ADataset%3B%0D%0A++++++conversion%3Aconversion_process+[%0D%0A++++++++conversion%3Aenhance+%3Fenhancement%0D%0A++++++]%0D%0A++++.%0D%0A++++%3Fenhancement+conversion%3Adate_pattern+%3Fpattern+.%0D%0A++}%0D%0A}%0D%0A&service-uri=&output=html&callback=&tqx=&tp=)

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
        ?enhancement conversion:pattern ?pattern .
      }
    }
