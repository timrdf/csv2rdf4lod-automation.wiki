### What is first

* VoID can be used to describe [which vocabularies a dataset uses](http://www.w3.org/TR/2011/NOTE-void-20110303/#vocabularies).

### What we will cover

* How csv2rdf4lod asserts `void:vocabulary` during conversion.
* How csv2rdf4lod-automation discovers `void:vocabulary` after conversion
    * ... thanks to [Linked Open Vocabularies](http://lov.okfn.org/dataset/lov/).
    * ... thanks to [prefix.cc](http://prefix.cc).

### Let's get to it

#### csv2rdf4lod during conversion

#### csv2rdf4lod-automation after conversion (via LOV)

`tdbquery --loc=manual/lov.rdf.tdb --query=../../src/preferredNamespaceUri.rq --results csv | grep -v "^namespace"`

#### csv2rdf4lod-automation after conversion (via prefix.cc)

### What is next

* [[Finding Linksets among Linked Data Bubbles]]