<center>csv2rdf4lod-automation is licensed under the [Apache License, Version 2.0](https://github.com/timrdf/csv2rdf4lod-automation/wiki/License)</center>

see [[conversion:predicate]].

```
a conversion:SubjectAnnotation;
conversion:predicate "p"; 
conversion:object "o"
```
```

<http://logd.tw.rpi.edu/source/twc-rpi-edu/dataset/iogds-upstream/version/2012-Jan-07/conversion/enhancement/1>
   a conversion:LayerDataset, void:Dataset;

   conversion:base_uri           "http://logd.tw.rpi.edu"^^xsd:anyURI;
   conversion:source_identifier  "twc-rpi-edu";
   conversion:dataset_identifier "iogds-upstream";
   conversion:version_identifier "2012-Jan-10";

   conversion:conversion_process [
      a conversion:EnhancementConversionProcess;
      conversion:enhancement_identifier "1";

      dcterms:creator <http://purl.org/twc/id/machine/lebot/MacBookPro6_2#lebot>;
      dcterms:created "2012-01-07T23:08:13-05:00"^^xsd:dateTime;

      conversion:delimits_cell ",";

      conversion:enhance [
         a conversion:SubjectAnnotation;
         conversion:predicate  dcterms:description;
         conversion:object     "This is an awesome description!";
      ];
```

### Historical note

Used to be (but was deprecated and replaced; no longer works):

```
ov:csvCol 0; 
conversion:predicate "p"; 
conversion:object "o"
```


### See also

* [[conversion:Enhancement]].
* created to resolve [issue 82](https://github.com/timrdf/csv2rdf4lod-automation/issues/82)
