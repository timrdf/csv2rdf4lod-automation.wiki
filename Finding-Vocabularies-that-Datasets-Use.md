### What is first

* VoID can be used to describe [which vocabularies a dataset uses](http://www.w3.org/TR/2011/NOTE-void-20110303/#vocabularies).

### What we will cover

* How csv2rdf4lod asserts `void:vocabulary` during conversion.
* How csv2rdf4lod-automation discovers `void:vocabulary` after conversion.

### Let's get to it

`tdbquery --loc=manual/lov.rdf.tdb --query=../../src/preferredNamespaceUri.rq --results csv | grep -v "^namespace"`

### What is next

* [[Finding Linksets among Linked Data Bubbles]]