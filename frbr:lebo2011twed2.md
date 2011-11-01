This page has materials for my second [TWed talk](http://tw.rpi.edu/web/TWed), which continues the introduction to [csv2rdf4lod](https://github.com/timrdf/csv2rdf4lod-automation/wiki) during [last month's TWed talk](https://github.com/timrdf/csv2rdf4lod-automation/wiki/frbr:lebo2011twed2).

For this talk, I promised to cover the converter's "advanced features". Before we do that, let's review the features we covered last time:

* Integration stages: [name](https://github.com/timrdf/csv2rdf4lod-automation/wiki/Conversion-process-phase%3A-name), [retrieve](https://github.com/timrdf/csv2rdf4lod-automation/wiki/Conversion-process-phase%3A-retrieve), ([adjust](https://github.com/timrdf/csv2rdf4lod-automation/wiki/Conversion-process-phase%3A-csv-ify)), [convert](https://github.com/timrdf/csv2rdf4lod-automation/wiki/Conversion-process-phase%3A-pull-conversion-trigger), ([enhance](https://github.com/timrdf/csv2rdf4lod-automation/wiki/Conversion-process-phase%3A-tweak-enhancement-parameters)), [publish](https://github.com/timrdf/csv2rdf4lod-automation/wiki/Conversion-process-phase%3A-publish), (enhance).
* The "Big Three" identifiers used to [name](https://github.com/timrdf/csv2rdf4lod-automation/wiki/Conversion-process-phase:-name) a dataset: Source, Dataset, and Version.
* Smart, naive bootstrap to contextualize the names of entities, and predicates, and classes.
* Raw versus Enhanced: two Layers describing the **same** entities.
* [Enhancement parameters](https://github.com/timrdf/csv2rdf4lod-automation/wiki/conversion:Enhancement): declarative, RDF, lightweight, domain-independent, re-applicable.
    * Structural enhancements: [conversion:HeaderRow](https://github.com/timrdf/csv2rdf4lod-automation/wiki/conversion:HeaderRow) because the header was on the fifth row.
    * symbol/interpretation conversion:null ([doc](https://github.com/timrdf/csv2rdf4lod-automation/wiki/conversion:interpret)) to prevent empty cells from producing empty triples.
    * [conversion:domain_name](https://github.com/timrdf/csv2rdf4lod-automation/wiki/conversion:domain_name) to rdf:type the rows.
    * [conversion:comment](https://github.com/timrdf/csv2rdf4lod-automation/wiki/conversion:comment) to add an rdfs:comment to the resulting predicate.
    * [conversion:range](https://github.com/timrdf/csv2rdf4lod-automation/wiki/conversion:range) rdfs:Resource to promote a cell value to a URI.
    * [conversion:range_name](https://github.com/timrdf/csv2rdf4lod-automation/wiki/conversion:range_name) to rdf:type the resources created from table cells.
    * [conversion:links_via](https://github.com/timrdf/csv2rdf4lod-automation/wiki/conversion:links_via) to assert owl:sameAs to DBPedia, GovTrack, and GeoNames.

By the end of the night, we got to:

```
      #conversion:interpret [                                       |           conversion:enhance [
      #   conversion:symbol        "";                              |              ov:csvRow 5;
      #   conversion:interpretation conversion:null;                |              a conversion:HeaderRow;
      #];                                                           |           ];
      #conversion:enhance [                                         |         conversion:interpret [
                                                                    >            conversion:symbol        "";
                                                                    >            conversion:interpretation conversion:null; 
                                                                    >         ];
                                                                    >         conversion:enhance [
      #   conversion:domain_template "tool_[r]";                              #   conversion:domain_template "tool_[r]";
      #   conversion:domain_name     "Tool";                        |            conversion:domain_name     "FarmersMarket";
      #];                                                           |         ];
      #conversion:enhance [                                                   #conversion:enhance [
      #   conversion:class_name "Tool";                                       #   conversion:class_name "Tool";
      #   conversion:subclass_of <http://purl.org/...>;                       #   conversion:subclass_of <http://purl.org/...>;
      #];                                                                     #];
      conversion:enhance [                                                    conversion:enhance [
         ov:csvCol          1;                                                   ov:csvCol          1;
         ov:csvHeader       "Geographic Coordinates for U.S. Farme  |            ov:csvHeader       "locaddstate";
         #conversion:label   "Geographic Coordinates for U.S. Farm  |            conversion:comment "State that the farmers' market is in.
         conversion:comment "";                                     |            conversion:range   rdfs:Resource; # was rdfs:Literal
         conversion:range   todo:Literal;                           |            conversion:range_name "State"; # was rdfs:Literal
                                                                    >            # Lod-linking:(owl:sameAs)
                                                                    >            conversion:links_via <http://www.rpi.edu/~lebot/lod-links
                                                                    >                                 <http://www.rpi.edu/~lebot/lod-links
                                                                    >                                 <http://www.rpi.edu/~lebot/lod-links
                                                                    >            conversion:subject_of dcterms:identifier;
```
On the agenda for tonight:

* [cr-vars.sh](https://github.com/timrdf/csv2rdf4lod-automation/wiki/Script:-cr-vars.sh) and ([[CSV2RDF4LOD environment variables]])
* [[Automated creation of a new Versioned Dataset]]
* [[Converting with cell based subjects]]
* https://github.com/timrdf/csv2rdf4lod-automation/wiki/conversion:subclass_of
* [publishing](https://github.com/timrdf/csv2rdf4lod-automation/wiki/Conversion-process-phase:-publish)
* [[Named graph organization]]
* [[Aggregating subsets of converted datasets]]
* [[Patterns versus Templates]]
* https://github.com/timrdf/csv2rdf4lod-automation/wiki/Script:-cr-test-conversion.sh
* [[Using template variables to construct new values]]
* [Version control strategies: only the essential minimum is needed](https://github.com/timrdf/csv2rdf4lod-automation/wiki/Version-control-strategies:-only-the-essential-minimum-is-needed)

[research_centers_web_v3_with_3yr_ave](https://docs.google.com/spreadsheet/ccc?key=0ApV67TM6Ml_wdEI3al9MaUI2WXVyVTZ1dE1OLUFKMkE&hl=en_US#gid=0)


### Web apps

* http://logd.tw.rpi.edu/demo/rpidemo/start.html
* http://logd.tw.rpi.edu/demo/rpidemo/static/research.html
    * NOTE that AFAIK, no one has made the second one "live" (in terms of
being driven by live queries rather than static JSON). Alvaro's center
detail pages are, however.