Example that finally pushed this long-needed feature to implementation: [hackerceo-org/vivo2doi](https://github.com/jimmccusker/twc-healthdata/blob/master/data/source/hackerceo-org/vivo2doi/version/e1.params.ttl#L101) ([draft modeling notes](https://hackpad.com/Nicks-VIVOPROV-poster-HOmt8Hl43S0))

Also done [here](https://github.com/timrdf/provenanceweb/blob/master/data/source/provenanceweb/file-format-mappings/version/file-format-mappings.csv.e1.params.ttl#L113) for file format prov:alternateOfs.

https://github.com/timrdf/csv2rdf4lod-automation/issues/383

```
public CSVtoRDF(...
   this.rowTopics = this.eParams.getRowTopics();
```

```
public Set<Resource> DefaultEnhancementParameters.getRowTopics() {
   @Override
   public Set<Resource> getRowTopics() {
     ...
         for( Statement statement : Iterations.asList(conn.getStatements(null, Conversion.topic, null, false)) ) {
            if( statement.getObject() instanceof Resource ) {
               topics.add((Resource) statement.getObject());
            }
         }
```


```
public void visit(CSVRecord record, long rowNum) {
      ...
      for( Resource topic : topDownTemplate(rowTopics, primary, ancillary) ) {
         if( topic instanceof URI ) {
            subjects.add((URI) topic);
         }
      }
```
### What is next

* [[Using template variables to construct new values]]