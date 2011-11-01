This page has materials for my second [TWed talk](http://tw.rpi.edu/web/TWed), which continues the introduction to [csv2rdf4lod](https://github.com/timrdf/csv2rdf4lod-automation/wiki) during [last month's TWed talk](https://github.com/timrdf/csv2rdf4lod-automation/wiki/frbr:lebo2011twed2).

I promised to discuss "advanced features" of the converter. Before we do that, let's review the features we covered last time:

* Integration stages:
    * (name, 
    * retrieve, 
    * [adjust], 
    * convert, 
    * [enhance], 
    * publish, 
    * [enhance])
* The "Big Three" identifiers used to name a dataset:
    * Source, 
    * Dataset, and 
    * Version.
* Smart, naive bootstrap to contextualize the names of entities, and predicates, and classes.
* Raw versus Enhanced: two Layers describing the same entities.
* Enhancement parameters: declarative, RDF, lightweight, domain-independent, re-apply.
    * Structural enhancements: [conversion:HeaderRow](https://github.com/timrdf/csv2rdf4lod-automation/wiki/conversion:HeaderRow)
    * symbol/interpretation conversion:null ([doc](https://github.com/timrdf/csv2rdf4lod-automation/wiki/conversion:interpret))
    * [conversion:domain_name](https://github.com/timrdf/csv2rdf4lod-automation/wiki/conversion:domain_name)
    * [conversion:comment](https://github.com/timrdf/csv2rdf4lod-automation/wiki/conversion:comment)
    * [conversion:range](https://github.com/timrdf/csv2rdf4lod-automation/wiki/conversion:range) rdfs:Literal and rdfs:Resource
    * [conversion:range_name](https://github.com/timrdf/csv2rdf4lod-automation/wiki/conversion:range_name)

[research_centers_web_v3_with_3yr_ave](https://docs.google.com/spreadsheet/ccc?key=0ApV67TM6Ml_wdEI3al9MaUI2WXVyVTZ1dE1OLUFKMkE&hl=en_US#gid=0)


### Web apps

* http://logd.tw.rpi.edu/demo/rpidemo/start.html
* http://logd.tw.rpi.edu/demo/rpidemo/static/research.html
    * NOTE that AFAIK, no one has made the second one "live" (in terms of
being driven by live queries rather than static JSON). Alvaro's center
detail pages are, however.