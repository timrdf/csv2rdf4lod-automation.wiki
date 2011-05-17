See [[conversion:Enhancement]].

```
   conversion:conversion_process [
      a conversion:EnhancementConversionProcess;
      conversion:enhancement_identifier "1";
        conversion:enhance [
           ov:csvRow 40040;
           a conversion:ExampleResource;
        ];
```

Subjects of the first, last and every hand-selected rows will become void:exampleResources:

```
<http://logd.tw.rpi.edu/source/ncbi-nlm-nih-gov/dataset/homologene/version/2011-Feb-15/conversion/enhancement/1>
  a void:Dataset;
  void:exampleResource homologene:homologyCluster_3 , 
                       homologene:homologyCluster_5 , 
                       homologene:homologyCluster_6 ,
                       homologene:homologyCluster_128030
.
```
### See also

* [[Examples versus Samples]]
* [[CSV2RDF4LOD_CONVERT_EXAMPLE_SUBSET_ONLY]] to convert only a portion of data (useful when developing enhancement parameters).