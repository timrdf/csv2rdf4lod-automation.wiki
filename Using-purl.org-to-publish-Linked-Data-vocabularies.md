### What is first

* Partial redirects described at http://purl.oclc.org/docs/faq.html#toc1.9

### What we will cover

### Let's get to it!

Previous namespaces:
* http://purl.org/twc/vocab/conversion/
* http://purl.org/twc/vocab/datafaqs#

Make a new one:
* http://prefix.cc/bte, submit namespace http://purl.org/twc/vocab/between-the-edges/
* Manage the OWL and TTL under version control:
    * https://github.com/timrdf/DataFAQs/blob/master/ontology/between-the-edges.owl
    * https://github.com/timrdf/DataFAQs/blob/master/ontology/between-the-edges.owl.ttl
* Host the OWL and TTL on your server
    * http://sparql.tw.rpi.edu/vocab/between-the-edges.ttl
    * http://sparql.tw.rpi.edu/vocab/between-the-edges.owl

(bte was moved to lodcloud.tw.rpi.edu/purl.org; and [issue 2183](https://scm.escience.rpi.edu/trac/ticket/2183#comment:1) helped handle the redirect correctly).

Add an Apache multi-view:

```
$ cat .htaccess 
Options +MultiViews
AddType application/rdf+xml .rdf .owl
AddType text/turtle .ttl
```

* __Create an Advanced PURL__ at [purl.org](http://purl.org/docs/purl.html)
    * __Path__ : /twc/vocab/between-the-edges/
    * __Type of PURL__ : `Partial-redirect PURL`
    * Target URL: http://sparql.tw.rpi.edu/vocab/between-the-edges#
    * __Maintainer IDs__ : `timrdf` (or, your user name in purl.org)

* __Create an new PURL__ at [purl.org](http://purl.org/docs/purl.html)
    * __Path__ : http://purl.org/twc/vocab/between-the-edges
    * Target URL: http://sparql.tw.rpi.edu/vocab/between-the-edges
    * __Maintainer IDs__ : `timrdf` (or, your user name in purl.org)

<img src="https://raw.github.com/timrdf/csv2rdf4lod-automation/master/doc/images/purl-org-partial-redirect-for-slash.png" alt="Creating an Advanced PURL"/>

<img src="https://raw.github.com/timrdf/csv2rdf4lod-automation/master/doc/images/purl-org-simple-redirect-for-base.png" alt="Creating a new PURL"/>

### What is next