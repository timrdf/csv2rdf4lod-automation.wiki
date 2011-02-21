See [[conversion:Enhancement]].

      conversion:enhance [
         ov:csvCol         1;
         ov:csvHeader     "Agency";
         conversion:includes <agency-footnote-symbol-interpretations.params.ttl>;
         conversion:domain_name "AgencyBudgetDistribution";
         conversion:label "Agency";
         conversion:comment "";
         conversion:range  rdfs:Resource;
         conversion:range_name "Agency";
      ];

### Ontology definition

    conversion:includes rdfs:domain [ owl:unionOf ( conversion:ConversionProcess conversion:Enhancement ) ] .