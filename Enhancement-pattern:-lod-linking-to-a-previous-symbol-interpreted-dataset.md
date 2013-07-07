(sorry, just pasting an email in for now)

which is OPTION 1

```
http://eg.com/lod-link/bio-units.ttl {
    bio:mgL dcterms:identifier "mg/L" .
}
```
+
```
… conversion:links_via <http://eg.com/lod-link/bio-units.ttl>,   <http://eg.com/lod-link/bio-units.ttl>;
```

and use that for the links_via, or should I add an interpretation of the SI units to the English label and then links_via the ontology?


which is OPTION 2

```
         ov:csvCol 4;
         
         conversion:links_via <http://eg.com/lod-link/bio-units.ttl>;
         conversion:interpret [
            conversion:symbol         "mg/L";
            conversion:interpretation "miligram per liter";
         ];
```

(and  no need for an external lod-link file.)


Or is it just a matter of taste?

Certainly, both would work.

OPTION 1 means that you have to manage a stand-alone linking file. That's bad for *this* dataset and if you only use it for this dataset. If you want to be "instance-hub"y, then go this route.

OPTION 2 lets you maintain the mapping directly in the eparms file, which makes sense when trying to enhance that specific dataset since the values could be source-specific.
OPTION 2 **also** lets you use your converted dataset as the lod-link file for a *second* dataset's conversion (which, gets you to a "bottom-up" instance hub).
This is because the converter annotates* the object of a links-via with conversion:symbol / conversion:interoperation notations.

For example, input:

```
date,location,rating
today,here,10
```

the following e-params views "here" as "Paris" and lod-links to dbpedia's URI:

```
      conversion:enhance [
         ov:csvCol          2;
         ov:csvHeader       "location";
         conversion:range   rdfs:Resource;
         a conversion:DirectSameAsEnhancement;
         conversion:interpret [
            conversion:symbol         "here";
            conversion:interpretation "Paris"; 
         ];
         conversion:links_via <https://raw.github.com/timrdf/csv2rdf4lod-automation/master/test/source/lebot/pass-through-symbol-interps/version/2013-Jul-06/manual/locations.ttl>;
      ];
```

produces:

```
dbpedia:Paris
   conversion:symbol "here" ;                       # This is your "mg/L"
   conversion:interpretation "Paris" .           # This is bioportals' "miligram per liter"

value_of_location:Paris 
   dcterms:identifier "here" ;        
   conversion:symbol "here" ;            
   conversion:interpretation "Paris" ;        
   rdfs:label "Paris" ;
   owl:sameAs dbpedia:Paris .

dbpedia:Paris prov:wasAttributedTo <http://dbpedia.org> .
```

(by "annotates*", I mean that it annotated value_of_location:Paris  for the past several years, but it will only annotate dbpedia:Paris after you update the converter b/c I just pushed it)


Then, in your next dataset conversion, you can links_via to the dump file / SPARQL query of the previous dataset, using the link predicates dcterms:identifier, and/or conversion:symbol and/or conversion:interpretation.
