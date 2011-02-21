### By adding prefixes into the parameters Turtle file

    :term_Mapping_2
       owl:annotatedTarget <http://knoesis.wright.edu/provenir/provenir.owl#process> ;

add:

    @prefix provenir:   <http://knoesis.wright.edu/provenir/provenir.owl#> .

result:

    :term_Mapping_2
       owl:annotatedTarget provenir:process ;

### By encoding it as actual parameters

done, but fill out an example.
```
:dataset conversion:conversion_process [
   conversion:interpret [                       
      vann:preferredNamespacePrefix "rdfs";    
      vann:preferredNamespaceUri    "http://www.w3.org/2000/01/rdf-schema#"; 
   ];                                           
] .
```

### What namespace prefixes do conversions use?

See [[Aggregating subsets of converted datasets]] for more queries against aggregated datasets.

[results](http://logd.tw.rpi.edu/sparql?query-option=text&query=PREFIX+vann%3A+++++++%3Chttp%3A%2F%2Fpurl.org%2Fvocab%2Fvann%2F%3E%0D%0APREFIX+conversion%3A+%3Chttp%3A%2F%2Fpurl.org%2Ftwc%2Fvocab%2Fconversion%2F%3E%0D%0A%0D%0ASELECT+distinct+%3Fnamespace+%3Fprefix%0D%0AWHERE+{%0D%0A++GRAPH+%3Chttp%3A%2F%2Flogd.tw.rpi.edu%2Fvocab%2FDataset%3E++{%0D%0A++++[]+vann%3ApreferredNamespacePrefix+%3Fprefix%3B%0D%0A+++++++vann%3ApreferredNamespaceUri++++%3Fnamespace%0D%0A++}%0D%0A}+order+by+%3Fnamespace+%3Fprefix%0D%0A&service-uri=&output=html&callback=&tqx=&tp=)

    PREFIX vann:       <http://purl.org/vocab/vann/>
    PREFIX conversion: <http://purl.org/twc/vocab/conversion/>

    SELECT distinct ?namespace ?prefix
    WHERE {
      GRAPH <http://logd.tw.rpi.edu/vocab/Dataset>  {
        [] vann:preferredNamespacePrefix ?prefix;
           vann:preferredNamespaceUri    ?namespace
      }
    } order by ?namespace ?prefix

### See also

* [[Querying datasets created by csv2rdf4lod]]