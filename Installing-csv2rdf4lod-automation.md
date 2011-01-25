(to see alternative descriptions, see [[csv2rdf4lod Tutorials]])

### Get the code

You can use `git` to get the code, or you can grab the [tarball](https://github.com/timrdf/csv2rdf4lod-automation/tarball/master) or [zip](https://github.com/timrdf/csv2rdf4lod-automation/zip/master). We recommend using `git`, since it more cleanly handles updating (and un-updating). The tarball and zip do provide a crude self-update mechanism (`update-csv2rdf4lod-bin.sh`), but it is not as eloquent. If you're worried about not knowing `git`, **don't worry** -- you only need to know two of its commands (`clone` and `pull`).

    bash-3.2$ cd ~/Desktop

    bash-3.2$ git clone git://github.com/timrdf/csv2rdf4lod-automation.git
    Cloning into csv2rdf4lod-automation...
    remote: Counting objects: 420, done.
    remote: Compressing objects: 100% (246/246), done.
    remote: Total 420 (delta 223), reused 300 (delta 159)
    Receiving objects: 100% (420/420), 4.57 MiB | 1.01 MiB/s, done.
    Resolving deltas: 100% (223/223), done.

### Install

(NOTE: csv2rdf4lod-automation currently provides environment variables as bash; if you'd like support for another shell, vote for the [issue on github](https://github.com/timrdf/csv2rdf4lod-automation/issues#issue/23))

    bash-3.2$ cd csv2rdf4lod-automation/
    
    bash-3.2$ ./install.sh 
    install.sh:
       has set $CSV2RDF4LOD_HOME to /Users/timrdf/Desktop/csv2rdf4lod-automation in source-me.sh
       created source-me.sh.

    What to do next:
       'source source-me.sh' to set environment variables.
        sourcing source-me.sh must be done each time you log in, so consider adding it to your .login/.bashrc.
    
    bash-3.2$ source source-me.sh
    --
    CSV2RDF4LOD_HOME                                         /Users/timrdf/Desktop/csv2rdf4lod-automation
    CSV2RDF4LOD_BASE_URI                                     http://logd.tw.rpi.edu
    CSV2RDF4LOD_BASE_URI_OVERRIDE                            (not required, $CSV2RDF4LOD_BASE_URI will be used.)
    ...

    use cr-vars.sh to see the environment variables that CSV2RDF4LOD uses to control execution flow.

As you're starting, you **only** need to worry about the environment variable `CSV2RDF4LOD_BASE_URI` -- change it to your data-hosting site:

    bash-3.2$ vi source-me.sh
    export CSV2RDF4LOD_BASE_URI="http://your.org"
    :wq

After setting `CSV2RDF4LOD_BASE_URI` in `source-me.sh`, you don't need to change any more, since `install.sh` set `CSV2RDF4LOD_HOME` for you and the rest have good defaults and can be tweaked later as you get more comfortable with converting and publishing.

**Make sure you `source csv2rdf4lod-automation/source-me.sh` in any shell invocation that you try to use csv2rdf4lod-automation -- the environment variables need to be set up.**

### Dependencies

The following dependencies are included in the distribution:

* [lod-materialize](https://github.com/kasei/lod-materialize) (though you'll need to `make` to compile the fast C-based version)
* [saxonb9-1-0-8j](http://saxon.sourceforge.net/) (The last version before Michael Kay removed Java extension support)
* [Sesame 2.3.1](http://www.openrdf.org/index.jsp) (and slf4j 1.5.6)
* [javacsv2.0](http://sourceforge.net/projects/javacsv/)

lod-materialize has perl and C implementations; you want the C version:

    cd csv2rdf4lod-automation/bin/lod-materialize/c/
    make

You don't need to do anything to set up Saxon and Sesame; they were added to your classpath by `install.sh`.

**The following dependencies are NOT included:**

Not having the following dependencies available will cause varying degrees of failure for csv2rdf4lod-automation:

* Java 6 JVM - needed to invoke the converter (so, relatively essential).
* curl - used to fetch URLs. (Used in at least `pcurl.sh` and `dg-create-dataset-dir.sh`)
* [tidy](http://tidy.sourceforge.net) - used when scraping HTML. (Used to parse data.gov info pages in `dg-create-dataset-dir.sh`)
* [rapper](http://download.librdf.org/source/) - a must-have for any semantic web practitioner; changes among different RDF serializations. (grab a tarball, read README)
* RDF::Trine - used by lod-materialize when publishing lod materializations; see [[How csv2rdf4lod uses RDF::Trine]].

### Verify the install

    bash-3.2$ cd ~Desktop/source
    bash-3.2$ cr-create-dataset-dir.sh https://github.com/timrdf/csv2rdf4lod-automation/raw/master/bin/dup/scraperwiki-com-uk-offshore-oil-wells-2011-Jan-24.xhtml

    rapper: Parsing URI https://github.com/timrdf/csv2rdf4lod-automation/raw/master/bin/dup/scraperwiki-com-uk-offshore-oil-wells-2011-Jan-24.xhtml with parser guess
    rapper: Serializing with serializer ntriples
    rapper: Guessed parser name 'rdfa'
    rapper: Parsing returned 7 triples
    _cr-create-dataset-dir.sh1295920437_33680.tmp does not exist; no justifications asserted.
    <https://github.com/timrdf/csv2rdf4lod-automation/raw/master/bin/dup/scraperwiki-com-uk-offshore-oil-wells-2011-Jan-24.xhtml#dataset>
       scraperwiki-com
          uk-offshore-oil-wells
             2011-Jan-24
    
    ---------------------------------- pcurl ---------------------------------------
    getting last mod xsddatetime
      % Total    % Received % Xferd  Average Speed   Time    Time     Time  Current
                                     Dload  Upload   Total   Spent    Left  Speed
      0     1    0     0    0     0      0      0 --:--:-- --:--:-- --:--:--     0
    getting redirect name
    200 OK (location: https://github.com/timrdf/csv2rdf4lod-automation/raw/master/bin/dup/scraperwiki-com-uk-offshore-oil-wells-2011-Jan-24.xhtml)
      % Total    % Received % Xferd  Average Speed   Time    Time     Time  Current
                                     Dload  Upload   Total   Spent    Left  Speed
      0     1    0     0    0     0      0      0 --:--:-- --:--:-- --:--:--     0
    getting last mod
    version: undated
    https://github.com/timrdf/csv2rdf4lod-automation/raw/master/bin/dup/scraperwiki-com-uk-offshore-oil-wells-2011-Jan-24.xhtml (mod --T)
    https://github.com/timrdf/csv2rdf4lod-automation/raw/master/bin/dup/scraperwiki-com-uk-offshore-oil-wells-2011-Jan-24.xhtml (mod --T) to scraperwiki-com-uk-offshore-oil-wells-2011-Jan-24.xhtml (@ 2011-01-24T20:54:07-05:00)
      % Total    % Received % Xferd  Average Speed   Time    Time     Time  Current
                                     Dload  Upload   Total   Spent    Left  Speed
    101  1928  101  1928    0     0   3305      0 --:--:-- --:--:-- --:--:-- 16338
    
    --------------------------------------------------------------------------------
                http://scraperwiki.com/scrapers/export/uk-offshore-oil-wells/
    
    ---------------------------------- pcurl ---------------------------------------
    getting last mod xsddatetime
      % Total    % Received % Xferd  Average Speed   Time    Time     Time  Current
                                     Dload  Upload   Total   Spent    Left  Speed
      0     0    0     0    0     0      0      0 --:--:-- --:--:-- --:--:--     0
    getting redirect name
    200 OK (location: http://scraperwiki.com/scrapers/export/uk-offshore-oil-wells/)
      % Total    % Received % Xferd  Average Speed   Time    Time     Time  Current
                                     Dload  Upload   Total   Spent    Left  Speed
      0     0    0     0    0     0      0      0 --:--:-- --:--:-- --:--:--     0
    getting last mod
    version: undated
    http://scraperwiki.com/scrapers/export/uk-offshore-oil-wells/ (mod --T)
    http://scraperwiki.com/scrapers/export/uk-offshore-oil-wells/ (mod --T) to uk-offshore-oil-wells (@ 2011-01-24T20:54:11-05:00)
      % Total    % Received % Xferd  Average Speed   Time    Time     Time  Current
                                     Dload  Upload   Total   Spent    Left  Speed
    100 3407k    0 3407k    0     0   103k      0 --:--:--  0:00:33 --:--:--  407k
    
    --------------------------------------------------------------------------------


    bash-3.2$ ls -lt scraperwiki-com/uk-offshore-oil-wells/2011-Jan-24/source/

    total 6856
    -rw-r--r--  1 lebot  staff  3489521 Jan 24 20:54 uk-offshore-oil-wells
    -rw-r--r--  1 lebot  staff     3441 Jan 24 20:54 uk-offshore-oil-wells.pml.ttl
    -rw-r--r--  1 lebot  staff     1928 Jan 24 20:54 scraperwiki-com-uk-offshore-oil-wells-2011-Jan-24.xhtml
    -rw-r--r--  1 lebot  staff     4278 Jan 24 20:54 scraperwiki-com-uk-offshore-oil-wells-2011-Jan-24.xhtml.pml.ttl

### What's next?

After understanding csv2rdf4lod's [[Directory Conventions]], you can follow through [[A quick and easy conversion]].
