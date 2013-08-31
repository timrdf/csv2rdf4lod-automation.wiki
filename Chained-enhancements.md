With a cell value (newline and all...):

```
[Tabels, D2R Server, Jena, Virtuoso] * Tabels (Conversion XLS to RDF) [http://idi.fundacionctic.org/tabels/]
* D2R Server
* Other specific tools based on Jena
* Virtuoso
```

We can chain enhancements:

```
      conversion:enhance [
         ov:csvCol          11;
         ov:csvHeader       "lod 3 (tools)";
         conversion:eg "[Tabels, D2R Server, Jena, Virtuoso]";
         conversion:enhance [
            ov:csvCol          11;
            conversion:interpret [
               conversion:regex "^\\[", "\\][\\d\\D]*";
               conversion:interpretation "";
            ];
            conversion:delimits_object ",\\s*";
            conversion:equivalent_property dcterms:references;
            conversion:range rdfs:Resource;
            conversion:range_template "[/sd]tool/[.]";
            a conversion:DirectSameAsEnhancement;
            conversion:links_via <../../../../lod-tools/version/2013-Aug-05/automatic/lod-tools.csv.e1.ttl>; 
                    # e.g. "Protege" 
                    #         -> http://purl.org/twc/lodcloud/source/us/dataset/survey-1-results/tool/Protege
                    #            -> http://purl.org/twc/lodcloud/id/tool/Protege
         ];
      ];
```

To get:

```
<http://purl.org/twc/lodcloud/source/us/dataset/survey-1-results/ctic-public-dataset/lod_3_tools>
   a pml:Answer;
   prov:wasDerivedFrom <http://purl.org/twc/lodcloud/source/us/survey-1-questions/lod_3_tools> ;
   dcterms:subject <http://purl.org/twc/lodcloud/source/us/dataset/survey-1-results/ctic-public-dataset> ;
   dcterms:description """[Tabels, D2R Server, Jena, Virtuoso] * Tabels (Conversion XLS to RDF) [http://idi.fundacionctic.org/tabels/]
* D2R Server
* Other specific tools based on Jena
* Virtuoso""" ;
   dcterms:references <http://purl.org/twc/lodcloud/source/us/dataset/survey-1-results/tool/Tabels>,
                      <http://purl.org/twc/lodcloud/id/tool/Tabels>,
                      <http://purl.org/twc/lodcloud/source/us/dataset/survey-1-results/tool/D2R_Server>,
                      <http://purl.org/twc/lodcloud/source/us/dataset/survey-1-results/tool/Jena>,
                      <http://purl.org/twc/lodcloud/source/us/dataset/survey-1-results/tool/Virtuoso>;
   ov:csvRow "59"^^xsd:integer ;
   ov:csvCol "11"^^xsd:integer .

<http://purl.org/twc/lodcloud/source/us/dataset/survey-1-results/tool/Tabels>
   dcterms:identifier "Tabels" ;
   a doap:Software ;
   owl:sameAs <http://purl.org/twc/lodcloud/id/tool/Tabels> .
```