<center>csv2rdf4lod-automation is licensed under the [Apache License, Version 2.0](https://github.com/timrdf/csv2rdf4lod-automation/wiki/License)</center>

Reading URIs is almost always easier when viewing them as CURIEs (aka QNames, like in XML). e.g., instead of:

```
<http://logd.tw.rpi.edu/source/visualizing-org/dataset/2010-global-agenda-council-interlinkage-survey/interlinkagesurveydata-metadata/typed/country/> 
   <http://purl.org/dc/terms/> "Ecosystems & Biodiversity" .
```

we get:

```
typed_council:Ecosystems_Biodiversity dcterms:identifier "Ecosystems & Biodiversity" .
```

Although an essential contributor to human readability, namespace abbreviations are not a fundamental part of RDF. Although RDF/XML and Turtle permit prefix declarations, passing the model through the N-TRIPLEs syntax will lose it all. In csv2rdf4lod, we do as much as we can to preserve this implicit and under-appreciated bit of knowledge.

We do it in three ways:

* By recognizing and reusing any prefix declarations you provide in the parameters
* By defining good prefixes for namespaces that the converter creates and uses
* By encoding those abbreviations explicitly into the converted RDF output

### Recognizing and reusing any prefix declarations you provide in the parameters

Prefix declarations are recognized in two forms. The first works for Turtle input files, while the second works for any input syntax.

__By adding prefixes into the parameters Turtle file__

    :term_Mapping_2
       owl:annotatedTarget <http://knoesis.wright.edu/provenir/provenir.owl#process> ;

add:

    @prefix provenir:   <http://knoesis.wright.edu/provenir/provenir.owl#> .

result:

    :term_Mapping_2
       owl:annotatedTarget provenir:process ;

__By encoding it as actual parameters__

Since prefix definitions get squashed in some belligerent RDF syntaxes, it is helpful to encode it in the RDF itself:

```
:dataset conversion:conversion_process [
   conversion:interpret [                       
      vann:preferredNamespacePrefix "provenir";    
      vann:preferredNamespaceUri    "http://knoesis.wright.edu/provenir/provenir.owl#"; 
   ];                                           
] .
```

Note either of these approaches is sufficient to achieve the same abbreviated result.

### Encoding those abbreviations explicitly into the RDF output of the conversion

[VANN](http://vocab.org/vann/.html)'s `vann:preferredNamespacePrefix`/`vann:preferredNamespaceUri` pairs are included in the conversion output, so they can persist. A nice consequent of this is being able to query any named graph for its prefix abbreviations:

```
PREFIX vann:    <http://purl.org/vocab/vann/>

CONSTRUCT {
 ?s vann:preferredNamespacePrefix ?prefix; vann:preferredNamespaceUri ?ns
}
WHERE {
 GRAPH <http://logd.tw.rpi.edu/source/epa-gov-mcmahon-ethan/dataset/environmental-reports/version/2011-Jan-12>  {
  ?s vann:preferredNamespacePrefix ?prefix; vann:preferredNamespaceUri ?ns
 }
}
```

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
