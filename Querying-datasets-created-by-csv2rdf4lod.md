Is there a way to know which datasets are fully loaded in the sparql endpoint? 

was there any update on this question? Is running the sparql query as below at <http://logd.tw.rpi.edu/sparql> return the complete list of loaded datasets?


    PREFIX conversion: <http://purl.org/twc/vocab/conversion/>
    SELECT ?g sum( ?triples ) as ?estimated_triples
    WHERE {
      GRAPH ?g  {
       ?g void:subset ?subdataset .
       ?subdataset conversion:num_triples ?triples .
       filter regex(?g, "data-gov")
      }
    } 
    GROUP BY ?g



bad sources:
    prefix dcterms:    <http://purl.org/dc/terms/>
    prefix conversion: <http://purl.org/twc/vocab/conversion/>
     
    SELECT count(distinct ?organization) as ?count
    WHERE {    
      graph <http://logd.tw.rpi.edu/vocab/Dataset> {      
        ?dataset a conversion:Dataset;
                 dcterms:source ?organization .
        filter(!regex(str(?organization),".*provenance_file.*"))
      }
    }


### latest dump file
Alvaro is using this query <http://logd.tw.rpi.edu/query/logd-data-list-latest-dump-file-for-dataset.sql> to obtain the latest dump for a dataset. However they appear only for some datasets (see <http://logd.tw.rpi.edu/datasets>)

    PREFIX foaf:       <http://xmlns.com/foaf/0.1/>
    PREFIX dcterms:    <http://purl.org/dc/terms/>
    prefix conversion: <http://purl.org/twc/vocab/conversion/>

    SELECT distinct ?dataset ?dump_file
    WHERE {
  
     graph <http://logd.tw.rpi.edu/vocab/Dataset> {
           ?dataset
                a conversion:Dataset;
                void:subset ?version .
           ?version a conversion:VersionedDataset .

      optional {
       ?version void:subset  ?layer .
       {
        {
         ?layer 
                void:dataDump ?dump_file ;
                dcterms:created ?creationtime .
        }
        UNION
        {
         ?descriminator conversion:num_triples ?triples .
         ?layer  
                 void:dataDump ?dump_file ;
                 dcterms:created ?creationtime .
        }
       }
      }
     }
    }
    ORDER BY DESC(?creationtime)

There are also queries leveraging [aggregated subsets of converted datasets](Aggregating subsets of converted datasets).

### Other pages showing queries

* [[Namespace prefix handling]]
* [[Aggregating subsets of converted datasets]]

### misc

<http://tw.rpi.edu/wiki/tw:17_Sept_2010_SWC_LOG_notes>

<http://logd.tw.rpi.edu/tutorial/exploring_logd_metadata_with_sparql>

(a few more sprinkled around)

<http://code.google.com/p/data-gov-wiki/issues/detail?id=35>