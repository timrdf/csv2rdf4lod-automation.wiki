See [[conversion:Enhancement]]. See also [[conversion:date_pattern]].

Patterns are processed by Java's [SimpleDateFormat](http://download.oracle.com/javase/6/docs/api/java/text/SimpleDateFormat.html).

### Queries

What kinds of patterns have been applied ([results](http://logd.tw.rpi.edu/sparql?query-option=text&query=prefix+conversion%3A+%3Chttp%3A%2F%2Fpurl.org%2Ftwc%2Fvocab%2Fconversion%2F%3E%0D%0A%0D%0Aselect+distinct+%3Fdatetime%0D%0Awhere+{%0D%0A++graph+%3Chttp%3A%2F%2Fpurl.org%2Ftwc%2Fvocab%2Fconversion%2FConversionProcess%3E+{%0D%0A++++%3Fdataset+conversion%3Aconversion_process+[%0D%0A++++++conversion%3Aenhancement_identifier+%3Fe%3B%0D%0A++++++conversion%3Aenhance+[+%0D%0A++++++++conversion%3Adatetime_pattern+%3Fdatetime%0D%0A++++++]%0D%0A++++]+%0D%0A++}%0D%0A}&service-uri=&output=html&callback=&tqx=&tp=))?:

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