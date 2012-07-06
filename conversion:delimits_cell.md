<center>csv2rdf4lod-automation is licensed under the [Apache License, Version 2.0](https://github.com/timrdf/csv2rdf4lod-automation/wiki/License)</center>

Structural [[conversion:Enhancement]]s:

* [[conversion:charset]] - to specify the character encoding of the input file.
* [[conversion:HeaderRow]] - to specify the row that contains header data (or [dimensional values](Converting with cell based subjects)).
* [[conversion:DataStartRow]] - to specify the first (inclusive) row that contains data.
    * __conversion:delimits_cell__ - to specify the character that terminates a cell.
    * [[conversion:Only_if_column]] - to omit processing a row if a certain column's value is missing.
    * [[conversion:Repeat_previous_if_empty_column]] - to "downfill" an empty cell with the value from above.
    * [[conversion:repeat_previous]] - to specify a value that indicates repetition (instead of just an [empty value](https://github.com/timrdf/csv2rdf4lod-automation/wiki/conversion:Repeat_previous_if_empty_column)).
    * [[conversion:Omitted]] - to specify a column to omit.
* [[conversion:DataEndRow]] - to specify the last (inclusive) row that contains data.

----

```
<http://logd.tw.rpi.edu/source/ncbi-gov/dataset/gene2pubmed/version/today/conversion/enhancement/1>
   a conversion:LayerDataset, void:Dataset;

   conversion:base_uri           "http://logd.tw.rpi.edu"^^xsd:anyURI;
   conversion:source_identifier  "ncbi-gov";
   conversion:dataset_identifier "gene2pubmed";
   conversion:version_identifier "today";

   conversion:conversion_process [
      a conversion:EnhancementConversionProcess;
      conversion:enhancement_identifier "1";

      dcterms:creator <http://tw.rpi.edu/web/inside/machine/lebot_macbook#lebot>;
      dcterms:created "2011-03-31T20:40:31-04:00"^^xsd:dateTime;

      conversion:delimits_cell "|";
```


BTW, to get a tab character in, use ```ctr-v <tab>```.

### See also

* [[conversion:delimits_object]] to construct multiple objects from a single cell by tokenizing it.
