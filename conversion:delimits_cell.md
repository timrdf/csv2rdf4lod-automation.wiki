See [[conversion:Enhancement]].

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