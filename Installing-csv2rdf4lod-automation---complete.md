<center>csv2rdf4lod-automation is licensed under the [Apache License, Version 2.0](https://github.com/timrdf/csv2rdf4lod-automation/wiki/License)</center>

### What's first?

This page extends the minimal installation introduced in [[Installing csv2rdf4lod automation]]. See that first. 

The [Prizms installer](https://github.com/timrdf/prizms/wiki/Installing-Prizms) accounts for everything on this page, so use that.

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

[issue 189](https://github.com/timrdf/csv2rdf4lod-automation/issues/189) proposes to have a script to run after installation to show what dependencies are met, or still need to be met.

**The following dependencies are NOT included:**

Not having the following dependencies available will cause varying degrees of failure for csv2rdf4lod-automation:

* SVN
    * Mac: "[Command Line Tools](http://benohead.com/mac-os-x-svn-subversion-missing-in-mountain-lion-10-8/)"
    * Ubuntu: `sudo apt-get install subversion`
* git <a id="git"></a>
    * Mac: [.dmg](http://git-scm.com/download/mac)
    * Ubuntu: `sudo apt-get install git-core`
* Java 6 JVM - needed to invoke the converter (so, relatively essential).
* curl - used to fetch URLs. (Used in at least [pcurl.sh](https://github.com/timrdf/csv2rdf4lod-automation/wiki/Script:-pcurl.sh) and `dg-create-dataset-dir.sh`)
    * `sudo apt-get install curl`
    * If curl can't handle https, try installing libssl-dev and re-building curl; building curl with ssl support needs header files such as `ldap_ssl.h` which requires the installation of the developer version of libssl. (Thanks to Linyun Fu for this note)
* [serdi](http://drobilla.net/software/serd/) has replaced some of csv2rdf4lod-automation's use of rapper, since rapper cannot handle large turtle files and serdi is a jet engine of reserialization.
    * Grab the [tarball](http://download.drobilla.net/serd-0.18.0.tar.bz2)
    * Don't believe their claim that "*This software requires only Python to build.*" (it requires gcc)
    * Follow the standard dance per INSTALL: `./waf configure`, then `sudo ./waf`, then `sudo ./waf install`
    * It'll show up at `/usr/local/bin/serdi`
* [rapper](http://download.librdf.org/source/) - a must-have for any semantic web practitioner; changes among different RDF serializations.
    * See [install page](http://librdf.org/raptor/INSTALL.html), but go to <http://download.librdf.org/source/> and grab the [latest tarball](http://download.librdf.org/source/raptor2-2.0.8.tar.gz).
    * Untar it, cd into it, and run `./configure; make; sudo make install`
    * Get `utils/rapper` on your path (e.g. export PATH=\`pwd\`/utils:$PATH).
    * or try `sudo apt-get install raptor-utils`
* [tidy](http://tidy.sourceforge.net) - used when scraping HTML. (Used to parse data.gov info pages in `dg-create-dataset-dir.sh`)
* RDF::Trine - used by lod-materialize when publishing lod materializations; see [[How csv2rdf4lod uses RDF::Trine]].
* URI::Escape - used by [pcurl.sh](https://github.com/timrdf/csv2rdf4lod-automation/blob/master/bin/util/pcurl.sh), [pvload.sh](https://github.com/timrdf/csv2rdf4lod-automation/blob/master/bin/util/pvload.sh) and [cache-queries.sh](https://github.com/timrdf/csv2rdf4lod-automation/blob/master/bin/util/cache-queries.sh).
    * `perl -MCPAN -e shell`
    * `perl -MCPAN -e install YAML`
    * `install URI::Escape`
    * `install Data::Dumper`
    * `install HTTP:Config`
    * `install LWP::UserAgent`
        * `sudo apt-cache search perl LWP::UserAgent`
        * `sudo apt-get install liblwp-useragent-determined-perl`
        * OR `cpan -f -i LWP::UserAgent`
    * `install IO::Socket::SSL`
    * `install Text::CSV_XS` and `install Text::CSV`
* SuRF and rdflib 3.x - used by pcurl.py and friends ([Jim McCusker](https://github.com/jimmccusker)'s contributions).
    * `easy_install -U surf surf.sesame2 surf.sparql_protocol surf.rdflib python-dateutil`
    * [Installing a certain version](http://stackoverflow.com/questions/3833011/easy-install-force-a-version)
* tdbloader / tdbquery
    * see https://github.com/timrdf/csv2rdf4lod-automation/wiki/Apache-Jena
    * see [install-csv2rdf4lod-dependencies.sh](https://github.com/timrdf/csv2rdf4lod-automation/blob/master/bin/util/install-csv2rdf4lod-dependencies.sh)
    * [tdb-0.8.2.zip](http://sourceforge.net/projects/jena/files/TDB/TDB-0.8.2/tdb-0.8.2.zip/download)
    * http://tw.rpi.edu/portal/Configuring_Joseki_%2B_Pellet_%2B_TDB
    * http://tw.rpi.edu/web/inside/endpoints/installing-tdb-and-joseki

### Rolling back with git

If the latest version of csv2rdf4lod-automation breaks something that you need before I can fix it, `git` can be used to "roll" you back to a previous version csv2rdf4lod-automation.

For example, if I wanted to roll back to the last commit of 2011-07-22,

I'd go to <https://github.com/timrdf/csv2rdf4lod-automation/commits/>

click <https://github.com/timrdf/csv2rdf4lod-automation/commit/27612cbe9ea45058beba260d899dba781a677a52>

copy the URL part: `27612cbe9ea45058beba260d899dba781a677a52`

do:

```
git checkout 27612cbe9ea45058beba260d899dba781a677a52
```

to roll back to 22 July.

Then, when I want to return to the latest, I:

```
git checkout master
```

### Misc - Alternative CSV Parsers

* <http://opencsv.sourceforge.net/> may have better licensing.