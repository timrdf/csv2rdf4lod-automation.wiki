
### 2011 July 9 - added another java library dependency

If you have installed csv2rdf4lod-automation before 2011 July 9, you will need to modify your source-me.sh:

```
CLASSPATH=$CLASSPATH:$CSV2RDF4LOD_HOME/bin/lib/javacsv2.0/javacsv.jar
export CLASSPATH
```

to become: 

```
CLASSPATH=$CLASSPATH:$CSV2RDF4LOD_HOME/bin/lib/javacsv2.0/javacsv.jar
CLASSPATH=$CLASSPATH:$CSV2RDF4LOD_HOME/bin/lib/commons-validator-1.3.1/commons-validator-1.3.1.jar
export CLASSPATH
```

If you have NOT installed before 2011 July 9, then install.sh will do this for you.


### See also

* [[Installing csv2rdf4lod automation - complete]]