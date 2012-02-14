<center>csv2rdf4lod-automation is licensed under the [Apache License, Version 2.0](https://github.com/timrdf/csv2rdf4lod-automation/wiki/License)</center>

The structure and ordering of the RDF output has been carefully designed to maximize readability for those who are interested in reading the output directly. Of course, navigation tools are useful, but they aren't what they need to be yet. Until then, we make it as easy on your eyes as possible if you're developing this stuff.

### Prefixes

### Discriminator (data subset)

When multiple data files.

### Property and class descriptions

Classes only appear in enhanced conversions; not raw.

### Primary RDF from rows

RDF fragment may be smaller in enhanced versions, because triples bundled to promoted URIs.

### Ancillary RDF from rows

This only occurs in enhanced conversions; not raw.


### Prefixes

### VANN

### VOID

### PML

### DOAP

### SCOVO num triples

### Repeat of metadata

    # CSV2RDF4LOD DATASET METADATA

### Only in published turtle: num log files

### "But where's the RDF/XML?"

The converter only outputs Turtle. Any standard tool (Jena, rapper) can be used on your system to decimate the readability of Turtle. Li Ding provides a web service [lodcx](http://data-gov.tw.rpi.edu/ws/lodcx.php) that will grab a Turtle file on the web and return RDF/XML.


### Related work

* <http://www.w3.org/Submission/CBD/>
