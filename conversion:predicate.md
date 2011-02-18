Arbitrary _attribute-value_ descriptions can be added to 1) the subjects created from a particular row __and__ 2) the objects created from a particular cell.

### Annotating the object

For a given `conversion:predicate/conversion:object` pair, the default behavior ("annotating the object") is to annotate the rdfs:Resource resulting from a cell value's resource promotion. This is the case for columns 1 and greater. Note that the `conversion:range` must be `rdfs:Resource` to promote the cell's value to a resource.

    conversion:enhance [
       ov:csvCol 1;
       conversion:predicate "Predicate for subjects pointing to column 1";
       conversion:object    "Value of predicate";
    ];

### Annotating the subject

see [[Enhancement pattern: adding units to measurements]] for an example. 




See also [[conversion:object]].