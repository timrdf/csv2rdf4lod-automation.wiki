<center>csv2rdf4lod-automation is licensed under the [Apache License, Version 2.0](https://github.com/timrdf/csv2rdf4lod-automation/wiki/License)</center>

_The RDF (esp. the provenance) looked surprisingly good._ -SM

### SPARQL endpoints containing csv2rdf4lod data

The following list of SPARQL endpoints contains RDF data converted by [csv2rdf4lod](https://github.com/timrdf/csv2rdf4lod-automation/wiki). See [[Querying datasets created by csv2rdf4lod]] for a list of queries that you can use to explore RDF data by the metadata created by csv2rdf4lod.

* <http://logd.tw.rpi.edu/sparql>
* <http://sparql.tw.rpi.edu/virtuoso/sparql>
    * View subset of Jim McCusker's [ArrayExpress data](http://sparql.tw.rpi.edu/ontowiki/view/?r=http%3A%2F%2Fbio2rdf.org%2Fgeneid%3A6203)
* <http://data.oceandrilling.org/sparql>
* <http://aquarius.tw.rpi.edu:8888/sparql>



<http://labs.mondeca.com/sparqlEndpointsStatus/index.html> shows a great SPARQL endpoint status panel.

### csv2rdf4lod skeletons under version control

A [[csv2rdf4lod-automation data root]] hosted on a public repository allows anyone to obtain the materials needed to reproduce the RDF data that someone else created with csv2rdf4lod.

* Linked Open Biomedical Data's skeleton is [on Google Code](http://code.google.com/p/twc-lobd/source/browse/#svn%2Ftrunk%2Ftwc-lobd%2Fdata%2Fsource)
* Semantic Water Quality Portal's skeleton is [on Google Code](http://code.google.com/p/swqp/source/browse/#svn%2Ftrunk%2Fdata%2Fsource)
* Linking Open Government Data's skeleton is [on Google Code](https://scm.escience.rpi.edu/svn/public/logd-csv2rdf4lod/data/source/) (WARNING: YMMV)


### lod-link files

These files can be referenced by [[conversion:links_via]] to assert entities within your dataset are owl:sameAs other more popular URIs for the same entities.

* Countries
    * <http://www.cs.utoronto.ca/~mfazel/lod-links/country-dbpedia.ttl>
    * http://id.loc.gov/vocabulary/countries.html
* U.S. States/Territories
    * <http://www.rpi.edu/~lebot/lod-links/state-fips-dbpedia.ttl>
    * <http://www.rpi.edu/~lebot/lod-links/state-fips-geonames.ttl>
    * <http://www.rpi.edu/~lebot/lod-links/state-fips-govtrack.ttl>
