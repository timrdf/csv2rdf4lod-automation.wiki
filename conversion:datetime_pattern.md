<center>csv2rdf4lod-automation is licensed under the [Apache License, Version 2.0](https://github.com/timrdf/csv2rdf4lod-automation/wiki/License)</center>

See [[conversion:Enhancement]]. See also [[conversion:date_pattern]].

Patterns are now processed with [Joda time](http://joda-time.sourceforge.net/apidocs/org/joda/time/format/DateTimeFormat.html).

Patterns used to be processed by Java's [SimpleDateFormat](http://download.oracle.com/javase/6/docs/api/java/text/SimpleDateFormat.html).

```
Tue 14 Dec 2010 01:49:21 +0000
```

### Step 1: Change the conversion:range to xsd:dateTime

```
  conversion:enhance [
     ov:csvCol         4;
     ov:csvHeader     "Completion_Date";
     conversion:label "Completion_Date";
     conversion:comment "";
     conversion:range  xsd:dateTime;
  ];
```

If you run the conversion without following Step 2 (below), you will see something like this in the stderr log:

```
bash-3.2$ ./convert-uk-offshore-oil-wells.sh 
...
DATETIME FAILED: "Tue 14 Dec 2010 01:49:21 +0000" !~ 0 patterns @ :thing_2 :completion_date
...
```

This is telling you that the string did not match any of the zero patterns provided. So let's add some patterns!

### Step 2: Add the conversion:datetime_pattern

This tells the converter how to parse the date. It is also very helpful to include a sample value using [[conversion:eg]], so you can see an example while you determine the pattern. It is also helpful for documentation in the future.

```
  conversion:enhance [
     ov:csvCol         4;
     ov:csvHeader     "Completion_Date";
     conversion:label "Completion_Date";
     conversion:eg           "Tue 14 Dec 2010 01:49:21 +0000";
     conversion:datetime_pattern "EEE dd MMM yyyy HH:mm:ss Z";
     conversion:comment "";
     conversion:range  xsd:dateTime;
  ];
```

Patterns should be specified using Java's SimpleDateFormat, whose table of variables is reproduced here:

<a href="http://download.oracle.com/javase/6/docs/api/java/text/SimpleDateFormat.html"><img src="https://github.com/timrdf/csv2rdf4lod-automation/raw/master/doc/images/java-SimpleDateFormat-table.png" alt="snapshot of Java's SimpleDateFormat patterns"/></a>

### Queries

What kinds of patterns have been applied to promote literal strings to date times ([results](http://logd.tw.rpi.edu/sparql?query-option=text&query=prefix+conversion%3A+%3Chttp%3A%2F%2Fpurl.org%2Ftwc%2Fvocab%2Fconversion%2F%3E%0D%0A%0D%0Aselect+distinct+%3Fdatetime%0D%0Awhere+{%0D%0A++graph+%3Chttp%3A%2F%2Fpurl.org%2Ftwc%2Fvocab%2Fconversion%2FConversionProcess%3E+{%0D%0A++++%3Fdataset+conversion%3Aconversion_process+[%0D%0A++++++conversion%3Aenhancement_identifier+%3Fe%3B%0D%0A++++++conversion%3Aenhance+[+%0D%0A++++++++conversion%3Adatetime_pattern+%3Fdatetime%0D%0A++++++]%0D%0A++++]+%0D%0A++}%0D%0A}&service-uri=&output=html&callback=&tqx=&tp=))?:

```
prefix conversion: <http://purl.org/twc/vocab/conversion/>

select distinct ?datetime
where {
  graph <http://purl.org/twc/vocab/conversion/ConversionProcess> {
    ?dataset conversion:conversion_process [
      conversion:enhancement_identifier ?e;
      conversion:enhance [ 
        conversion:datetime_pattern ?datetime
      ]
    ] 
  }
}
```
