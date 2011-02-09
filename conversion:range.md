[[conversion:range rdfs:Resource]] or [[conversion:range rdfs:Literal]]

or xsd:integer, xsd:decimal

### What datasets use this enhancement?

    PREFIX rdfs:       <http://www.w3.org/2000/01/rdf-schema#>
    PREFIX conversion: <http://purl.org/twc/vocab/conversion/>

    SELECT distinct ?dataset
    WHERE {
      GRAPH <http://purl.org/twc/vocab/conversion/ConversionProcess> {
        ?dataset a void:Dataset;
          conversion:conversion_process [
            conversion:enhance [
               conversion:range rdfs:Resource;
            ];
          ]
        .
      }
    }