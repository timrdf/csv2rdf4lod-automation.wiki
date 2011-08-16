* <http://sadiframework.org>
* <http://code.google.com/p/sadi/source/browse/#svn%2Ftrunk>
* <http://sadiframework.org/training/>

### Notes on SADI for LOBD with Jim McC

Jim McCusker created a python API that can be used to create a SADI service. This adds a third language to the two that already exist (Java and Perl).

Installing Jim's python API:

* sadi.googlecode.com
* <http://sadi.googlecode.com/files/sadi-0.1.1-py2.6.egg>
* `sudo easy_install http://sadi.googlecode.com/files/sadi-0.1.1-py2.6.egg`

Some python += rdf references:

* http://code.google.com/p/rdflib/wiki/Learning
* http://diveintopython.org/
* http://en.wikipedia.org/wiki/RDFLib

protege's SADI plugin or [curl to POST](http://superuser.com/questions/149329/how-do-i-make-a-post-request-with-curl) an RDF file to it.

```
curl http://localhost:9090/HomologeneClusterConsistency > HomologeneClusterConsistency.rdf 
```

Jim started a collection of services for LOBD in its [google code svn](http://code.google.com/p/twc-lobd/source/browse/#svn%2Ftrunk%2Ftwc-lobd%2Fservices%2Fsadi%2Fservices).

```
curl -F "file=@post-me.ttl.rdf" http://localhost:9090/HomologeneClusterConsistency
```

Listing of SADI services with a [SPARQL endpoint](http://sadiframework.org/registry/sparql/): http://sadiframework.org/registry/ (NOT easy to find from their [home page](http://sadiframework.org/registry/validate/)).

### Attempt 1: Homologene cluster SADI service

http://localhost:9090/HomologeneClusterConsistency

### TODOs

* wrap prefix.cc?
* expose PMM