### What's first?

This page extends the minimal installation introduced in [[Installing csv2rdf4lod automation]]. See that first. 

For announcements that affect existing installations, see [[announcements regarding distribution]].

### Included Dependencies

The following dependencies are included in the distribution:

* [lod-materialize](https://github.com/kasei/lod-materialize) (though you'll need to `make` to compile the fast C-based version)
    * [redland](http://librdf.org/) is needed to compile the c version.
* [saxonb9-1-0-8j](http://saxon.sourceforge.net/) (The last version before [Michael Kay removed Java extension support](http://old.nabble.com/Saxon-HE-9.2.0.2%3A-calling-Java-extension-function-fails-ts24853115.html))
* [Sesame 2.3.1](http://www.openrdf.org/index.jsp) (and slf4j 1.5.6)
* [javacsv2.0](http://sourceforge.net/projects/javacsv/)
* [commons-validator-1.3.1](http://commons.apache.org/validator/download_validator.cgi)

lod-materialize has perl and C implementations; you want the C version:

    cd csv2rdf4lod-automation/bin/lod-materialize/c/
    make

You don't need to do anything to set up Saxon and Sesame; they were added to your classpath by `install.sh`.

### Dependencies Not Included

**The following dependencies are NOT included:**

Not having the following dependencies available will cause varying degrees of failure for csv2rdf4lod-automation:

* Java 6 JVM - needed to invoke the converter (so, relatively essential).
* curl - used to fetch URLs. (Used in at least [pcurl.sh](https://github.com/timrdf/csv2rdf4lod-automation/wiki/Script:-pcurl.sh) and `dg-create-dataset-dir.sh`)
* [rapper](http://download.librdf.org/source/) - a must-have for any semantic web practitioner; changes among different RDF serializations.
    * See [install page](http://librdf.org/raptor/INSTALL.html), but go to <http://download.librdf.org/source/> and grab the latest tarball.
    * Do the usual `./configure; make; sudo make install` and get `utils/rapper` on your path.
* [tidy](http://tidy.sourceforge.net) - used when scraping HTML. (Used to parse data.gov info pages in `dg-create-dataset-dir.sh`)
* RDF::Trine - used by lod-materialize when publishing lod materializations; see [[How csv2rdf4lod uses RDF::Trine]].
* URI::Escape - used by pvload.sh and cache-queries.sh.

### Misc - Alternative CSV Parsers

* <http://opencsv.sourceforge.net/>