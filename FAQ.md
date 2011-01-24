__Q__: *How do I install csv2rdf4lod-automation?*

* see [[Installing csv2rdf4lod automation]]

__Q__: *What dependencies does csv2rdf4lod-automation have?*

Most dependencies are included, but some are not:

* Java 6 JVM
* curl
* tidy - http://tidy.sourceforge.net
* rapper - http://download.librdf.org/source/ (grab a tarball, read README to ./configure; make; make install)
* RDF::Trine, see [[How csv2rdf4lod uses RDF::Trine]]

FYI, some dependencies that we include are:

* [lod-materialize](https://github.com/kasei/lod-materialize) (though you'll need to `make` to compile the fast C-based version)
* [saxonb9-1-0-8j](http://saxon.sourceforge.net/) (The last version before Michael Kay removed Java extension support)
* [Sesame 2.3.1](http://www.openrdf.org/index.jsp) (and slf4j 1.5.6)

__Q__: *[[Is pcurl.sh hanging?]]*

__Q__: *Who is using csv2rdf4lod?*

* Well, I guess just Tetherless World :-/ 
* Please let us know if you know of any other adoptions.
* See [[List of SPARQL endpoints containing datasets produced by csv2rdf4lod]]

FAQs elsewhere that should be consolidated to this page:

* http://logd.tw.rpi.edu/lab/faq/what_conventions_should_we_use_when_choosing_conversionsource_identifier_conversiondataset_identifier_and_conversionversion_identifier
* http://logd.tw.rpi.edu/lab/faq/how_do_we_identify_versions_abstract_dataset
* http://logd.tw.rpi.edu/lab/faq/why_csv2rdf4lods_cr-create-convert-shsh_not_creating_script_instead_just_printing_it_out