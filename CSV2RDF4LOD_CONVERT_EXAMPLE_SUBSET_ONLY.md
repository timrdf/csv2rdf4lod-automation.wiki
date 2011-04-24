Sample subsets are created every time a conversion is done. These samples are helpful when exploring or prototyping large datasets.

```
bash-3.2$ cr-vars.sh 
--
CSV2RDF4LOD_HOME                                         /Users/timrdf/csv2rdf4lod
...
...
CSV2RDF4LOD_CONVERT_NUMBER_EXAMPLE_ROWS                  2

```

If you are developing enhancements for a large dataset and would like to convert only a small portion to see the results, set:

```
bash-3.2$ export CSV2RDF4LOD_CONVERT_EXAMPLE_SUBSET_ONLY=true
```


```
CSV2RDF4LOD_CONVERT_EXAMPLE_SUBSET_ONLY                  false
```


### See also

* [[Conversion process phase: retrieve]] for examples and discussion of the kinds of files that are created in `automatic/`.