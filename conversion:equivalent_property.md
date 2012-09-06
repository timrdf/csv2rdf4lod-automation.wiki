<center>csv2rdf4lod-automation is licensed under the [Apache License, Version 2.0](https://github.com/timrdf/csv2rdf4lod-automation/wiki/License)</center>

See [[conversion:Enhancement]].

### What it does

if you don't use equiv_prop, then the converter generates a property named after the column header (or conversion:label).

if you DO use equiv_prop, the it uses the given property instead.



### Example

```
First,Last,Location
Tim,Lebo,NY
Jim,McCusker,CT
```

```
      conversion:enhance [
         ov:csvCol         1;
         ov:csvHeader                   "First";
         conversion:equivalent_property  foaf:givenName;
         conversion:range                rdfs:Literal;
      ];
      conversion:enhance [
         ov:csvCol         2;
         ov:csvHeader                   "Last";
         conversion:equivalent_property  foaf:familyName;
         conversion:range                rdfs:Literal;
      ];
      conversion:enhance [
         ov:csvCol         3;
         ov:csvHeader                   "Location";
         conversion:equivalent_property  foaf:based_near;
         conversion:range                rdfs:Resource;
      ];
```

results in:

```
:thing_2 foaf:firstName "Tim"; foaf:familyName "Lebo" ;     foaf:based_near :NY .
:thing_3 foaf:firstName "Jim"; foaf:familyName "McCusker" ; foaf:based_near :CT .
```



### Advanced Example 

[google spreadsheet of prov-xg's vocabulary mappings](https://spreadsheets.google.com/ccc?key=0ArTeDpS4-nUDdFBrQ3ZJMXROUHh4SmxRUVE5V0QwbVE&hl=en#gid=0) -> [csv export](http://spreadsheets.google.com/tq?tqx=out:csv&tq=select%20*&key=0ArTeDpS4-nUDdFBrQ3ZJMXROUHh4SmxRUVE5V0QwbVE) -> 
[interpretation parameters](https://github.com/timrdf/plunk/blob/master/ontologies/source/spreadsheets-google-com/prov-xgs-vocabulary-mappings/version/2011-Feb-11/manual/prov-xgs-provenance-mappings.csv.e1.params.ttl) -> [enhancement 1 output](https://github.com/timrdf/plunk/blob/master/ontologies/source/spreadsheets-google-com/prov-xgs-vocabulary-mappings/version/2011-Feb-11/publish/spreadsheets-google-com-prov-xgs-vocabulary-mappings-2011-Feb-11.e1.ttl).

      conversion:enhance [
         ov:csvCol         19;
         ov:csvHeader                   "Reference Term";
         conversion:equivalent_property  owl:annotatedSource;
         conversion:label               "Reference Term";
         conversion:range                rdfs:Resource;
      ];

__results__

```
:term_Mapping_2 
   dcterms:isReferencedBy 
   <http://logd.tw.rpi.edu/source/spreadsheets-google-com/dataset/prov-xgs-vocabulary-mappings/version/2011-Feb-11> ;
   a                     local_vocab:Term_Mapping ;

   owl:annotatedSource   opm:Process ;
   owl:annotatedProperty skos:broadMatch ;
   owl:annotatedTarget   provenir:process ;

   rdfs:seeAlso          prov-xg-wiki:Mappings ;
   ov:csvRow             "2"^^xsd:integer .
```

### What is next

* [[conversion:subproperty_of]] to include the local property AND the more useful one.
* [[Converting with cell based subjects]] to override `rdf:value` to a specified predicate.
