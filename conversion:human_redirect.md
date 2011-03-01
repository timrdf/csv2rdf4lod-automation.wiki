todo

```
?ds conversion:conversion_process [ 
   conversion:enhance [
      conversion:human_redirect ?redirect;
   ];
]";
```

### Implementation

```
            for( String baseURI : eParams.getSubjectHumanRedirects() ) {
               conn2.add(vf.createURI(baseURI+subjectR), FOAF.primaryTopic, subjectR);
            }
```