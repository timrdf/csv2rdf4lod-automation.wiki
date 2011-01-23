Although order does not matter for the triples on a conversion:Enhancement, the following order is suggested to align with the order in which they affect the triple asserted. Note that this is FULLY conceptual; order of enhancement specification (and application) is irrelevant. This order could be used when designing a GUI for constructing the enhancement parameters.

* `ov:csvCol` - referencing the column that this enhancement affects.
* `conversion:property_name` - an alternative way to reference the column via its resulting predicate's local name. NOTE: not implemented.
* `ov:csvHeader` - PURELY an (OWL) annotation property; a "poor-man's provenance" from the CSV header to aid identification between the original data file, the enhancements modifying it, and its resulting instance data.
* `ov:bundled_by` - this changes the subject of the triples instantiated by the current column.
* `conversion:domain_template` (see [[DEPRECATING: conversion:domain_template]]) - this changes the name of the subject.
* `conversion:domain_name` - this names the rdfs:label of the rdf:type of the subject; the class URI is constructed from this label.
* `conversion:label` - this will become the rdfs:label of the predicate created for the triples instantiated by the current column.
* `conversion:comment` - this will become the rdfs:comment of the predicate created for the triples instantiated by the current column.
* `conversion:range_template` - this changes the name of the object.
* `conversion:range_name` - this names the rdfs:label of the rdf:type of the object; the class URI is constructed from this label.