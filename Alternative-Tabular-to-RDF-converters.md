[csv2rdf4lod](Home) is a tool by some folks in the [Tetherless World Constellation](http://tw.rpi.edu/web/) at RPI. It is currently being used as part of the infrastructure of their [Linking Open Government Data](http://logd.tw.rpi.edu) project. [Tim Lebo](http://tw.rpi.edu/instances/TimLebo) wrote it with some invaluable design suggestions from [Greg Williams](http://tw.rpi.edu/instances/GregoryToddWilliams).

(todo: this page is about......) (todo: Alternative to what?)

Please note that this converter was **NOT** used to produce the RDF available from <http://www.data.gov>, such as <http://www.data.gov/semantic/data/alpha/92/dataset-92.rdf.gz>. That was from some code somewhere in <http://code.google.com/p/data-gov-wiki/source/browse/>.

Toolsets that produce RDF from tabular data abound. Each has a different set of features and can be better suited for different situations. Below is the start of a list with some points highlighting advantages and disadvantages. (Special thanks to Jim McCusker, Paola, Li, and Greg for their help in developing this list)

### Google Refine

* Browser based
* Faceted browsing
* Concurrent editing for efficient manual data cleaning
* Reconciliation with Freebase
* Programmatic control of values
* DERI offers module that exports to RDF: <http://lab.linkeddata.deri.ie/2010/grefine-rdf-extension/>

### UMBC MS thesis
* Arbitrary target structures
* [http://ebiquity.umbc.edu/paper/html/id/480/T2LD-An-automatic-framework-for-extracting-interpreting-and-representing-tables-as-Linked-Data](http://ebiquity.umbc.edu/paper/html/id/480/T2LD-An-automatic-framework-for-extracting-interpreting-and-representing-tables-as-Linked-Data)

### OWL spreadsheets

### Spain I-SEM submission
* <http://portal.acm.org/citation.cfm?id=1839753>

### Tetherless World's data-gov converter
* <http://code.google.com/p/data-gov-wiki/source/browse/#svn>
* Chunks output into multiple files to suit Tabulator's memory constraints.
* Uses hash-based URIs for quick and easy Linked Data deployment.

### Other listings
* [http://esw.w3.org/ConverterToRdf](http://esw.w3.org/ConverterToRdf)
* [http://www.opendataday.org/wiki/Tools](http://www.opendataday.org/wiki/Tools)

### RDBToOnto
* <http://www.tao-project.eu/researchanddevelopment/demosanddownloads/RDBToOnto.html>

### Others
* [http://data.semanticweb.org/pdfs/iswc/2009/paper203.pdf](http://data.semanticweb.org/pdfs/iswc/2009/paper203.pdf)
* [http://rdf123.umbc.edu/](http://rdf123.umbc.edu/)
* [http://www.webont.org/owled/2010/papers/owled2010_submission_17.pdf](http://www.webont.org/owled/2010/papers/owled2010_submission_17.pdf)
* "A Direct Mapping of Relational Data to RDF" as a First Public Working Draft. <http://www.w3.org/TR/rdb-direct-mapping/>
* <http://www.epimorphics.com/web/wiki/generating-rdf-csv-example-using-xlwrap>
* [M2: a Language for Mapping Spreadsheets to OWL](http://www.webont.org/owled/2010/papers/owled2010_submission_17.pdf) from OWLED 2010