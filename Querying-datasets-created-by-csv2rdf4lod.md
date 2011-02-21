### Other pages showing queries

* [[Namespace prefix handling]]
* [[Aggregating subsets of converted datasets]]
* [[Dataset composition resulting from naming by source, dataset, and version]]

### What version of the converter was used?

    PREFIX dcterms:    <http://purl.org/dc/terms/>
    PREFIX doap:       <http://usefulinc.com/ns/doap#>
    PREFIX pmlp:       <http://inference-web.org/2.0/pml-provenance.owl#>
    PREFIX pmlj:       <http://inference-web.org/2.0/pml-justification.owl#>
    PREFIX conversion: <http://purl.org/twc/vocab/conversion/>

    SELECT distinct ?dataset ?engine ?revision ?identifier
    WHERE {
      GRAPH <http://logd.tw.rpi.edu/vocab/Dataset>  {

        ?dataset a conversion:VersionedDataset; 
                 void:dataDump ?dumpFile .

        ?ns pmlj:hasConclusion ?dumpFile;
            pmlj:isConsequentOf [
               a pmlj:InferenceStep;
               pmlj:hasInferenceEngine ?engine
            ]
        .
        optional { ?engine doap:revision      ?revision   }
        optional { ?engine dcterms:identifier ?identifier }
      }
    } order by ?engine


### Drafts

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



### Historical notes

* <http://tw.rpi.edu/wiki/tw:17_Sept_2010_SWC_LOG_notes>
* <http://logd.tw.rpi.edu/tutorial/exploring_logd_metadata_with_sparql>
* <http://logd.tw.rpi.edu/tutorial/How_to_find_datasets_using_the_LOGD_sparql_endpoint>
* <http://code.google.com/p/data-gov-wiki/issues/detail?id=35>

(a few more sprinkled around)
