See [[Suggested ordering of predicates on a conversion:Enhancement]].

### Example 

[google spreadsheet of prov-xg's vocabulary mappings](https://spreadsheets.google.com/ccc?key=0ArTeDpS4-nUDdFBrQ3ZJMXROUHh4SmxRUVE5V0QwbVE&hl=en#gid=0) -> [google spreadsheet csv export](http://spreadsheets.google.com/tq?tqx=out:csv&tq=select%20*&key=0ArTeDpS4-nUDdFBrQ3ZJMXROUHh4SmxRUVE5V0QwbVE) -> 
[interpretation parameters](https://github.com/timrdf/plunk/tree/master/ontologies/source/spreadsheets-google-com/prov-xgs-vocabulary-mappings/version/2011-Feb-11/manual) -> [enhancement 1 output](https://github.com/timrdf/plunk/tree/master/ontologies/source/spreadsheets-google-com/prov-xgs-vocabulary-mappings/version/2011-Feb-11/publish).

      conversion:enhance [
         ov:csvCol         19;
         ov:csvHeader     "Reference Term";
         conversion:equivalent_property owl:annotatedSource;
         conversion:label "Reference Term";
         conversion:comment "";
         conversion:range  rdfs:Resource;
      ];

__results__

    :term_Mapping_2 
       dcterms:isReferencedBy <http://logd.tw.rpi.edu/source/spreadsheets-google-com/dataset/prov-xgs-vocabulary-mappings/version/2011-Feb-11> ;
       a local_vocab:Term_Mapping ;
       owl:annotatedProperty skos:broadMatch ;
       owl:annotatedTarget provenir:process ;
       rdfs:seeAlso prov-xg-wiki:Mappings ;
       owl:annotatedSource opm:Process ;
       ov:csvRow "2"^^xsd:integer .