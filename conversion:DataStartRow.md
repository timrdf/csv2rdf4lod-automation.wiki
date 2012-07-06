<center>csv2rdf4lod-automation is licensed under the [Apache License, Version 2.0](https://github.com/timrdf/csv2rdf4lod-automation/wiki/License)</center>

Structural [[conversion:Enhancement]]s:

* [[conversion:charset]] - to specify the character encoding of the input file.
* [[conversion:HeaderRow]] - to specify the row that contains header data (or [dimensional values](Converting with cell based subjects)).
* __conversion:DataStartRow__ - to specify the first (inclusive) row that contains data.
    * [[conversion:delimits_cell]] - to specify the character that terminates a cell.
    * [[conversion:Only_if_column]] - to omit processing a row if a certain column's value is missing.
    * [[conversion:Repeat_previous_if_empty_column]] - to "downfill" an empty cell with the value from above.
    * [[conversion:repeat_previous]] - to specify a value that indicates repetition (instead of just an [empty value](https://github.com/timrdf/csv2rdf4lod-automation/wiki/conversion:Repeat_previous_if_empty_column)).
    * [[conversion:Omitted]] - to specify a column to omit.
* [[conversion:DataEndRow]] - to specify the last (inclusive) row that contains data.

----

See [[conversion:HeaderRow]].

7 is the first row with data.

```
   conversion:conversion_process [
      conversion:enhance [
         ov:csvRow 7;
         a conversion:DataStartRow;
      ];
```

See also [[conversion:DataEndRow]].

### Queries

Which datasets start data rows at positions other than immediately after the header ([results](http://logd.tw.rpi.edu/sparql?query-option=text&query=PREFIX+ov%3A+%3Chttp%3A%2F%2Fopen.vocab.org%2Fterms%2F%3E%0D%0Aprefix+geonames%3A+++%3Chttp%3A%2F%2Fwww.geonames.org%2Fontology%23%3E%0D%0Aprefix+conversion%3A+%3Chttp%3A%2F%2Fpurl.org%2Ftwc%2Fvocab%2Fconversion%2F%3E%0D%0A%0D%0Aselect+distinct+%3Fdataset+%3Frow%0D%0Awhere+{%0D%0A++graph+%3Chttp%3A%2F%2Fpurl.org%2Ftwc%2Fvocab%2Fconversion%2FConversionProcess%3E+{%0D%0A++++%3Fdataset+conversion%3Aconversion_process+[%0D%0A++++++conversion%3Aenhancement_identifier+%3Fe%3B%0D%0A++++++conversion%3Aenhance+[+%0D%0A++++++++ov%3AcsvRow+%3Frow%3B%0D%0A++++++++a+conversion%3ADataStartRow%3B%0D%0A++++++]%0D%0A++++]+%0D%0A++}%0D%0A}%0D%0A&service-uri=&output=html&callback=&tqx=&tp=)):

```
PREFIX ov: <http://open.vocab.org/terms/>
prefix geonames:   <http://www.geonames.org/ontology#>
prefix conversion: <http://purl.org/twc/vocab/conversion/>

select distinct ?dataset ?row
where {
  graph <http://purl.org/twc/vocab/conversion/ConversionProcess> {
    ?dataset conversion:conversion_process [
      conversion:enhancement_identifier ?e;
      conversion:enhance [ 
        ov:csvRow ?row;
        a conversion:DataStartRow;
      ]
    ] 
  }
}
```
