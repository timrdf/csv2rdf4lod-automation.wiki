See [[Suggested ordering of predicates on a conversion:Enhancement]].

### Example

### Ontology

[[conversion:Enhancement]]

    conversion:bundled_by 
        rdfs:domain conversion:Enhancement;
        rdfs:range [ owl:unionOf ( [[conversion:ImplicitBundle]] [[conversion:ExplicitBundle]] ) ] .

[[conversion:ImplicitBundle]] is explicitly typed and has [[conversion:property_name]] and [[conversion:type_name]]. implicit bundle does NOT have a ov:csvCol.

    conversion:ImplicitBundle 
        rdfs:subClassOf [ owl:onProperty ov:csvCol;                owl:maxCardinality 0; a owl:Restriction ] ,
                        [ owl:onProperty conversion:property_name; owl:cardinality    1; a owl:Restriction ] ,
                        [ owl:onProperty conversion:type_name;     owl:maxCardinality 1; a owl:Restriction ] .

[[conversion:ExplicitBundle]] must have an ov:csvCol .

    conversion:ExplicitBundle 
        rdfs:subClassOf [ owl:onProperty ov:csvCol;                owl:minCardinality 1; a owl:Restriction ] ,
                        [ owl:onProperty conversion:property_name; owl:maxCardinality 0; a owl:Restriction ] ,
                        [ owl:onProperty conversion:type_name;     owl:maxCardinality 0; a owl:Restriction ] .

see also [[conversion:property_name]], [[conversion:type_name]] .

Currently still being described at [[Enhancement Parameters Reference]]; will transition to here.

### What datasets use this enhancement?