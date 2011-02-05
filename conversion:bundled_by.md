rdfs:range is an [[conversion:ImplicitBundle]] or an [[conversion:ExplicitBundle]] (which are disjoint).

implicit bundle is explicitly typed and has property_name and type_name. implicit bundle does NOT have a ov:csvCol.

explicit bundle has an ov:csvCol .


Currently still being described at [[Enhancement Parameters Reference]]; will transition to here.


    conversion:ImplicitBundle rdfs:subClassOf [ a owl:Restriction; owl:onProperty ov:csvCol; owl:maxCardinality 0 ] .

    conversion:ExplicitBundle rdfs:subClassOf [ a owl:Restriction; owl:onProperty ov:csvCol; owl:minCardinality 1 ] .