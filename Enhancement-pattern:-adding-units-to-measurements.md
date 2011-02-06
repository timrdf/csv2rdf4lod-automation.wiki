### Row-based

Since 1 is the first column, 0 can represent the row.

      @prefix muo: <http://purl.oclc.org/NET/muo/muo#> .
  
      conversion:enhance [
         ov:csvCol         0;
         conversion:predicate muo:measuredIn;
         conversion:object    <http://dbpedia.org/resource/United_States_dollar>;
      ];

results in:

    @prefix dbpedia: <http://dbpedia.org/resource/> .

    :agencyBudgetDistribution_6 
       a vocab:AgencyBudgetDistribution ;
       muo:measuredIn dbpedia:United_States_dollar ;

### Cell-based

         @prefix muo: <http://purl.oclc.org/NET/muo/muo#> .

         conversion:predicate muo:measuredIn;
         conversion:object    <http://dbpedia.org/resource/United_States_dollar>;

result:

    typed_agency:thing_1_2
       muo:measuredIn <http://dbpedia.org/resource/United_States_dollar> .

See also [[conversion:predicate]] and [[conversion:object]].