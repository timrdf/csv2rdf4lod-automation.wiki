# Definition 

A [[BadgeP Format]] that emits valid [[tic turtle in comments]].

# Recommended file extension

`.properties` to follow suit with the Java half; the first line declares itself as `#!/bin/bash` to complete the hybrid.

# Example

```
#!/bin/bash
#3> <> dcterms:format <https://github.com/timrdf/csv2rdf4lod-automation/wiki/H0n3y-BadgeR> .
#3> <https://github.com/timrdf/csv2rdf4lod-automation/wiki/A-guided-tour-of-csv2rdf4lod's-Turtle-dump-file>
#3>   <prov:wasDerivedFrom <https://docs.oracle.com/cd/E23095_01/Platform.93/ATGProgGuide/html/s0204propertiesfileformat01.html>,
#3>                        <https://www.linux.com/training-tutorials/writing-simple-bash-script/> .
num_wires=3
```

# Parser

```
for device in `find manual -name "*.properties"`; do # <= manual/foo/nas.properties
   splash "$device"
   echo "Will error out if splash did not parse: ${network?$err}"
```

# Etymology

* [[BadgeP Format]], with RDF sweetness added.
* "P" becomes the "R" of RDF to turn the format into a furry water-based animal.
* And, of course [youtube](https://www.youtube.com/watch?v=box0-koAuIY).
* "e" becomes "[3](https://simple.wikipedia.org/wiki/Leet)" for the number of elements in an unqualified RDF statement.
* "o" becomes "[0](https://simple.wikipedia.org/wiki/Leet)" for the amount of cares that our furry friend gives about adopting complex mundane file formats.
* With bees, turtles, and badgers who wouldn't have a good day?