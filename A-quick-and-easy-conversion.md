### What's first?

* Well, you should have already gone through [[Installing csv2rdf4lod automation]].
* You should be familiar with the [[Directory Conventions]] so you put things in the right places.

### A "Hello World" conversion.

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


### An example

Let's say we are interested in some oil well data shown at [ScraperWiki](http://scraperwiki.com/scrapers/uk-offshore-oil-wells/), which offers a URL for the CSV: [http://scraperwiki.com/scrapers/export/uk-offshore-oil-wells/](http://scraperwiki.com/scrapers/export/uk-offshore-oil-wells/). As data curators, we'll need to choose identifiers for our `source`, `dataset`, and `version`, so we choose `scraperwiki-com`, `uk-offshore-oil-wells`, and `2011-Jan-24`, respectively. Knowing these values, we can make the directory:

    bash-3.2$ cd ~/Desktop/source
    bash-3.2$ mkdir -p scraperwiki-com/uk-offshore-oil-wells/version/2011-Jan-24

### What's next?

* You could read about how csv2rdf4lod has been used to address [[Real world examples]].