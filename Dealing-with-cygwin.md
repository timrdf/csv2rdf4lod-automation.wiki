<center>csv2rdf4lod-automation is licensed under the [Apache License, Version 2.0](https://github.com/timrdf/csv2rdf4lod-automation/wiki/License)</center>

the source-me.sh created by [install.sh](https://github.com/timrdf/csv2rdf4lod-automation/blob/master/install.sh) produces:
 
```
CLASSPATH=$CLASSPATH:$CSV2RDF4LOD_HOME/bin/dup/csv2rdf4lod.jar
CLASSPATH=$CLASSPATH:$CSV2RDF4LOD_HOME/bin/dup/openrdf-sesame-2.3.1-onejar.jar
CLASSPATH=$CLASSPATH:$CSV2RDF4LOD_HOME/bin/dup/slf4j-api-1.5.6.jar
CLASSPATH=$CLASSPATH:$CSV2RDF4LOD_HOME/bin/dup/slf4j-nop-1.5.6.jar
CLASSPATH=$CLASSPATH:$CSV2RDF4LOD_HOME/bin/dup/pml.jar
CLASSPATH=$CLASSPATH:$CSV2RDF4LOD_HOME/bin/lib/javacsv2.0/javacsv.jar
```

Which cygwin doesn't like because of delimiters and quoting. The following should work:

```
CLASSPATH="$CLASSPATH;$CSV2RDF4LOD_HOME/bin/dup/csv2rdf4lod.jar"
CLASSPATH="$CLASSPATH;$CSV2RDF4LOD_HOME/bin/dup/openrdf-sesame-2.3.1-onejar.jar"
CLASSPATH="$CLASSPATH;$CSV2RDF4LOD_HOME/bin/dup/slf4j-api-1.5.6.jar"
CLASSPATH="$CLASSPATH;$CSV2RDF4LOD_HOME/bin/dup/slf4j-nop-1.5.6.jar"
CLASSPATH="$CLASSPATH;$CSV2RDF4LOD_HOME/bin/lib/javacsv2.0/javacsv.jar"
```

Does anyone have recommendations for detecting cygwin other than [googling it](http://www.google.com/search?q=detecting+cygwin+in+bash&ie=utf-8&oe=utf-8&aq=t&rls=org.mozilla:en-US:official&client=firefox-a)?

<http://www.inonit.com/cygwin/faq/>
