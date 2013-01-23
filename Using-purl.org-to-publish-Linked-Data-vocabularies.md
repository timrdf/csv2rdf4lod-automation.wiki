### What is first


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

Add an Apache multi-view:

```
$ cat .htaccess 
Options +MultiViews
AddType application/rdf+xml .rdf .owl
AddType text/turtle .ttl
```

### What is next