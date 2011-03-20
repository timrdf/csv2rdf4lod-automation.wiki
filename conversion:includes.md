See [[conversion:Enhancement]] and [[Reusing enhancement parameters for multiple versions or datasets]].

The most extensive use of `conversion:includes` was for [NITRD's dataset](http://logd.tw.rpi.edu/source/nitrd-gov/dataset/federal_research_and_development_budget_for_networking_and_information_technology/version/2011-Jan-27); see the enhancement parameters in it's [provenance directory](http://logd.tw.rpi.edu/source/nitrd-gov/provenance_file/federal_research_and_development_budget_for_networking_and_information_technology/version/2011-Jan-27/manual/).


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