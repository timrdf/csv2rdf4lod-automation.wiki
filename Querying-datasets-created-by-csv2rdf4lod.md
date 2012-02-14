<center>csv2rdf4lod-automation is licensed under the [Apache License, Version 2.0](https://github.com/timrdf/csv2rdf4lod-automation/wiki/License)</center>

csv2rdf4lod includes an extensive amount of metadata when it converts tabular data to RDF, allowing us to query and navigate among datasets in more ways than just having the data. This page collects and organizes queries that have been useful for exploring datasets aggregated by an aggregator using csv2rdf4lod. See [[list of SPARQL endpoints containing datasets produced by csv2rdf4lod]] for some places that you can execute these queries.

### Other pages showing queries

* [[Namespace prefix handling]]
* [[Dataset composition resulting from naming by source, dataset, and version]] **
* [[Aggregating subsets of converted datasets]]
* [[Provenance]]
    * [[Querying HTTP redirect provenance to find new dataset versions]]
    * [[Named graphs that know where they came from]]
    * [[Wake of conversion: a temporal profile]]
* [[Analyzing the explicit connectivity of disparate datasets]]
* [[conversion:links_via]]

### What version of the converter was used?

Show a time line of which version of the converter was used, how many datasets were converted with it, when it was last used ([results](http://logd.tw.rpi.edu/sparql?query-option=text&query=PREFIX+dcterms%3A++++%3Chttp%3A%2F%2Fpurl.org%2Fdc%2Fterms%2F%3E%0D%0APREFIX+doap%3A+++++++%3Chttp%3A%2F%2Fusefulinc.com%2Fns%2Fdoap%23%3E%0D%0APREFIX+pmlp%3A+++++++%3Chttp%3A%2F%2Finference-web.org%2F2.0%2Fpml-provenance.owl%23%3E%0D%0APREFIX+pmlj%3A+++++++%3Chttp%3A%2F%2Finference-web.org%2F2.0%2Fpml-justification.owl%23%3E%0D%0APREFIX+conversion%3A+%3Chttp%3A%2F%2Fpurl.org%2Ftwc%2Fvocab%2Fconversion%2F%3E%0D%0A%0D%0ASELECT+distinct+max%28%3Fdate%29+as+%3Fmodified+%3Fconverter+%3Fconverter_doap_revision+count%28%3Fdataset%29+as+%3Fcount++%0D%0AWHERE+{%0D%0A++GRAPH+%3Chttp%3A%2F%2Flogd.tw.rpi.edu%2Fvocab%2FDataset%3E++{%0D%0A%0D%0A++++%3Fdataset+a+conversion%3AVersionedDataset%3B+%0D%0A+++++++++++++void%3AdataDump+%3FdumpFile+.%0D%0A++++optional+{+%3Fdataset+dcterms%3Amodified+%3Fdate+}%0D%0A%0D%0A++++%3Fns+pmlj%3AhasConclusion+%3FdumpFile%3B%0D%0A++++++++pmlj%3AisConsequentOf+[%0D%0A+++++++++++a+pmlj%3AInferenceStep%3B%0D%0A+++++++++++pmlj%3AhasInferenceEngine+%3Fconverter%0D%0A++++++++]%0D%0A++++.%0D%0A++++optional+{+%3Fconverter+doap%3Arevision+%3Fconverter_doap_revision+}%0D%0A++}%0D%0A}+group+by+%3Fconverter+%3Fconverter_doap_revision+order+by+desc%28%3Fmodified%29+%3Fcount%0D%0A&service-uri=&output=html&callback=&tqx=&tp=)). A "fully up to date" data aggregation repository would have a single row; the more rows, the less the datasets have been kept up to date.

```
PREFIX dcterms:    <http://purl.org/dc/terms/>
PREFIX doap:       <http://usefulinc.com/ns/doap#>
PREFIX pmlp:       <http://inference-web.org/2.0/pml-provenance.owl#>
PREFIX pmlj:       <http://inference-web.org/2.0/pml-justification.owl#>
PREFIX conversion: <http://purl.org/twc/vocab/conversion/>

SELECT distinct max(?date) as ?modified ?converter ?converter_doap_revision count(?dataset) as ?count  
WHERE {
  GRAPH <http://logd.tw.rpi.edu/vocab/Dataset>  {

    ?dataset a conversion:VersionedDataset; 
             void:dataDump ?dumpFile .
    optional { ?dataset dcterms:modified ?date }

    ?ns pmlj:hasConclusion ?dumpFile;
        pmlj:isConsequentOf [
           a pmlj:InferenceStep;
           pmlj:hasInferenceEngine ?converter
        ]
    .
    optional { ?converter doap:revision ?converter_doap_revision }
  }
} group by ?converter ?converter_doap_revision order by desc(?modified) ?count
```

### What datasets have owl:sameAs (by querying the enhancement parameters)

What datasets reference resources that are `owl:sameAs` other resources ([results](http://logd.tw.rpi.edu/sparql?query-option=text&query=PREFIX+dcterms%3A++++%3Chttp%3A%2F%2Fpurl.org%2Fdc%2Fterms%2F%3E%0D%0APREFIX+ov%3A+++++++++%3Chttp%3A%2F%2Fopen.vocab.org%2Fterms%2F%3E%0D%0APREFIX+conversion%3A+%3Chttp%3A%2F%2Fpurl.org%2Ftwc%2Fvocab%2Fconversion%2F%3E%0D%0ASELECT+distinct+%3Flayer+%3Fcol+%3Flabel+%3Flod_link%0D%0AWHERE+{%0D%0A++graph+%3Chttp%3A%2F%2Fpurl.org%2Ftwc%2Fvocab%2Fconversion%2FConversionProcess%3E+{%0D%0A++++%3Flayer%0D%0A+++++++conversion%3Aconversion_process+[%0D%0A++++++++++conversion%3Aenhance+[%0D%0A+++++++++++++ov%3AcsvCol+%3Fcol%3B%0D%0A+++++++++++++conversion%3Alabel+%3Flabel%3B%0D%0A+++++++++++++conversion%3Alinks_via+%3Flod_link%3B%0D%0A++++++++++]%3B%0D%0A+++++++]%0D%0A++++.%0D%0A++}%0D%0A}&service-uri=&output=html&reset-cache=on&callback=&tqx=&tp=))? Note, this queries the metadata and **NOT** the instance data, so we're lickity-split on execution time.

```
PREFIX dcterms:    <http://purl.org/dc/terms/>
PREFIX ov:         <http://open.vocab.org/terms/>
PREFIX conversion: <http://purl.org/twc/vocab/conversion/>
SELECT distinct ?layer ?col ?label ?lod_link
WHERE {
  graph <http://purl.org/twc/vocab/conversion/ConversionProcess> {
    ?layer
       conversion:conversion_process [
          conversion:enhance [
             ov:csvCol ?col;
             conversion:label ?label;
             conversion:links_via ?lod_link;
          ];
       ]
    .
  }
}
```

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

### Latest version of a dataset

[results](http://logd.tw.rpi.edu/sparql?query-option=text&query=PREFIX+void%3A++++%3Chttp%3A%2F%2Frdfs.org%2Fns%2Fvoid%23%3E%0D%0APREFIX+dcterms%3A+%3Chttp%3A%2F%2Fpurl.org%2Fdc%2Fterms%2F%3E%0D%0A%0D%0ASELECT+%3Fsubset+%3Fmodified%0D%0AWHERE+{%0D%0A++GRAPH+%3Chttp%3A%2F%2Flogd.tw.rpi.edu%2Fvocab%2FDataset%3E+{%0D%0A++++%3Chttp%3A%2F%2Flogd.tw.rpi.edu%2Fsource%2Fdata-gov%2Fdataset%2F92%3E+void%3Asubset+%3Fsubset+.%0D%0A++++optional+{+%3Fsubset+dcterms%3Amodified+%3Fmodified+}%0D%0A++}%0D%0A}order+by+desc%28%3Fmodified%29&service-uri=&output=html&callback=&tqx=&tp=):

```
PREFIX void:    <http://rdfs.org/ns/void#>
PREFIX dcterms: <http://purl.org/dc/terms/>

SELECT ?subset ?modified
WHERE {
  GRAPH <http://logd.tw.rpi.edu/vocab/Dataset> {
    <http://logd.tw.rpi.edu/source/data-gov/dataset/92> void:subset ?subset .
    optional { ?subset dcterms:modified ?modified }
  }
}order by desc(?modified)
```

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

### Provenance queries

Trying to get to the param files (so we can count their triples so quantify effort to create them).

Use case: find the parameters used during the conversion. (querying this is now difficult and needs to be eased)

```
PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
PREFIX pmlp: <http://inference-web.org/2.0/pml-provenance.owl#>
PREFIX pmlj: <http://inference-web.org/2.0/pml-justification.owl#>

PREFIX conversion: <http://purl.org/twc/vocab/conversion/>
SELECT distinct ?conclusion
WHERE {
  GRAPH <http://logd.tw.rpi.edu/vocab/Dataset>  {
    ?versioned rdf:first ?thing .
    ?thing pmlj:hasConclusion ?conclusion .
    ?conclusion pmlp:hasFormat <http://inference-web.org/registry/FMT/RDFAbstractSyntax.owl#RDFAbstractSyntax> .
  }
}
```

Finding all of the sources:

```
PREFIX pmlp: <http://inference-web.org/2.0/pml-provenance.owl#>
PREFIX irw:  <http://www.ontologydesignpatterns.org/ont/web/irw.owl#>

SELECT ?url
WHERE {
  GRAPH <http://logd.tw.rpi.edu/vocab/Dataset> {
               ?url a pmlp:Source .
    optional { ?url irw:redirectsTo ?none }
                      filter(!bound(?none))
  }
}
```


Finding datasets from their conversion parameters:

```
prefix conversion: <http://purl.org/twc/vocab/conversion/>

select ?dataset
where {
  graph <http://purl.org/twc/vocab/conversion/ConversionProcess> {
    ?dataset conversion:conversion_process [
    ] 
  }
  GRAPH <http://logd.tw.rpi.edu/vocab/Dataset> {
    ?dataset a []
  }
  #GRAPH <http://purl.org/twc/vocab/conversion/MetaDataset> {
  #  ?dataset a []
  #}
}
```

### Datasets that have been converted, but do not have the "minimal metadata"

Modifying [LOGD's dataset listing query](http://logd.tw.rpi.edu/query/logd-data-list-unversioned-dataset3.sparql) with negation (er.. OPTIONAL{}+!BOUND()..) shows datasets that have been converted but do not have metadata ([results](http://logd.tw.rpi.edu/sparql?query-option=text&query=PREFIX+foaf%3A+++++++%3Chttp%3A%2F%2Fxmlns.com%2Ffoaf%2F0.1%2F%3E%0D%0APREFIX+dcterms%3A++++%3Chttp%3A%2F%2Fpurl.org%2Fdc%2Fterms%2F%3E%0D%0APREFIX+conversion%3A+%3Chttp%3A%2F%2Fpurl.org%2Ftwc%2Fvocab%2Fconversion%2F%3E%0D%0APREFIX+catalog%3A++++%3Chttp%3A%2F%2Flogd.tw.rpi.edu%2Fsource%2Ftwc-rpi-edu%2Fdataset%2Fdataset-catalog%2Fvocab%2Fenhancement%2F1%2F%3E%0D%0APREFIX+ds92%3A+++++++%3Chttp%3A%2F%2Flogd.tw.rpi.edu%2Fsource%2Fdata-gov%2Fdataset%2F92%2Fvocab%2Fenhancement%2F1%2F%3E%0D%0ASELECT+DISTINCT+%3Fdataset+%3FDataset_Identifier+%3FPage+%3FTitle+%3FAgency+%3FDescription+%3Fhomepage+SUM%28%3Ftriples%29+as+%3FNumber_of_Triples%0D%0AWHERE+{%0D%0A%09GRAPH+%3Chttp%3A%2F%2Flogd.tw.rpi.edu%2Fvocab%2FDataset%3E+{%0D%0A%09%09%3Fdataset%0D%0A%09%09%09a+conversion%3ADataset%3B%0D%0A%09%09%09foaf%3AisPrimaryTopicOf+%3FPage+%3B%0D%0A%09%09%09dcterms%3Aidentifier+%3FDataset_Identifier+%3B%0D%0A%09%09%09void%3Asubset+%3Fversion+.%0D%0A%09%09%3Fversion+a+conversion%3AVersionedDataset+.%0D%0A%09%09%3Fversion+void%3Asubset+%3Flayer+.%0D%0A%09%09{%0D%0A%09%09%09%3Flayer+conversion%3Anum_triples+%3Ftriples+.%0D%0A%09%09%09%3Flayer+void%3AdataDump+%3Fdump_file.%0D%0A%09%09}+UNION+{%0D%0A%09%09%09%3Flayer+void%3Asubset+%3Fdescriminator+.%0D%0A%09%09%09%3Fdescriminator+conversion%3Anum_triples+%3Ftriples+.%0D%0A%09%09%09%3Flayer+void%3AdataDump+%3Fdump_file.%0D%0A%09%09}%0D%0A%09}%0D%0A%0D%0A%09OPTIONAL+{+%0D%0A%0D%0A++++++++GRAPH+%3Chttp%3A%2F%2Fpurl.org%2Ftwc%2Fvocab%2Fconversion%2FMetaDataset%3E+{%0D%0A%09%09%3Fdataset+dcterms%3Atitle+%3FTitle+.%0D%0A%09%09%3Fdataset+dcterms%3Adescription+%3FDescription.%0D%0A%09%09%3Fdataset+catalog%3Asource_agency+[+rdfs%3Alabel+%3FAgency+]%0D%0A%09%09OPTIONAL+{%0D%0A%09%09%09%3Fdataset+foaf%3Ahomepage+%3Fhomepage+.%0D%0A%09%09}%0D%0A%09}+%0D%0A+++++++}%0D%0A+++++++FILTER%28!BOUND%28%3FTitle%29%29%0D%0A}%0D%0AORDER+BY+%3FDataset_Identifier%0D%0A&service-uri=&output=html&callback=&tqx=&tp=)):

```
PREFIX foaf:       <http://xmlns.com/foaf/0.1/>
PREFIX dcterms:    <http://purl.org/dc/terms/>
PREFIX conversion: <http://purl.org/twc/vocab/conversion/>
PREFIX catalog:    <http://logd.tw.rpi.edu/source/twc-rpi-edu/dataset/dataset-catalog/vocab/enhancement/1/>
PREFIX ds92:       <http://logd.tw.rpi.edu/source/data-gov/dataset/92/vocab/enhancement/1/>
SELECT DISTINCT ?dataset ?Dataset_Identifier ?Page ?Title ?Agency 
                ?Description ?homepage SUM(?triples) as ?Number_of_Triples
WHERE {
	GRAPH <http://logd.tw.rpi.edu/vocab/Dataset> {
		?dataset
			a conversion:Dataset;
			foaf:isPrimaryTopicOf ?Page ;
			dcterms:identifier ?Dataset_Identifier ;
			void:subset ?version .
		?version a conversion:VersionedDataset .
		?version void:subset ?layer .
		{
			?layer conversion:num_triples ?triples .
			?layer void:dataDump ?dump_file.
		} UNION {
			?layer void:subset ?descriminator .
			?descriminator conversion:num_triples ?triples .
			?layer void:dataDump ?dump_file.
		}
	}

	OPTIONAL { 

        GRAPH <http://purl.org/twc/vocab/conversion/MetaDataset> {
		?dataset dcterms:title ?Title .
		?dataset dcterms:description ?Description.
		?dataset catalog:source_agency [ rdfs:label ?Agency ]
		OPTIONAL {
			?dataset foaf:homepage ?homepage .
		}
	} 
       }
       FILTER(!BOUND(?Title))
}
ORDER BY ?Dataset_Identifier
```

### Debugging: dataset pages for layers and sub-layers

```
PREFIX rdfs:       <http://www.w3.org/2000/01/rdf-schema#>
PREFIX xsd:        <http://www.w3.org/2001/XMLSchema#>
PREFIX dcterms: <http://purl.org/dc/terms/>
PREFIX ov:         <http://open.vocab.org/terms/>
PREFIX conversion: <http://purl.org/twc/vocab/conversion/>

SELECT distinct *
WHERE {
  GRAPH <http://logd.tw.rpi.edu/source/nitrd-gov/dataset/federal_research_and_development_budget_for_networking_and_information_technology/version/2011-Jan-27> {
     ?d foaf:isPrimaryTopicOf ?p .
     FILTER(ISURI(?d))
     optional { ?d dcterms:contributor ?c }
  }
}
order by ?d
```

### Scratch

The majority of named graphs are versioned datasets. How big are they? (This does not include multi-part dasets)

```
prefix void: <http://rdfs.org/ns/void#>
PREFIX conversion: <http://purl.org/twc/vocab/conversion/>
SELECT ?triples ?versioned
WHERE {
  GRAPH ?versioned {
   ?abstract  void:subset ?versioned .
   ?versioned void:subset ?layer .
   ?layer conversion:num_triples ?triples .
  }
}order by desc(?triples)
```

```
prefix void: <http://rdfs.org/ns/void#>
PREFIX conversion: <http://purl.org/twc/vocab/conversion/>
SELECT sum(?triples)
WHERE {
  GRAPH ?versioned {
   ?abstract  void:subset ?versioned .
   ?versioned void:subset ?layer .
   ?layer conversion:num_triples ?triples .
  }
}
```

### Dump files for most recent versions of an abstract dataset

```
PREFIX dcterms:    <http://purl.org/dc/terms/>
PREFIX conversion: <http://purl.org/twc/vocab/conversion/>
# Get the dump files for the most recently modified versions of any MetaDataset
# Omit the dump files for any version of the same abstract dataset that is older than another version.
SELECT ?versioned ?modified (MIN(?d) AS ?dump)
WHERE {
   {
       SELECT ?abstract (MAX(?m) AS ?modified)
       WHERE {
           GRAPH ?g {
               ?abstract void:subset [ void:subset [ a conversion:LayerDataset, conversion:MetaDataset ]; dcterms:modified ?m ]
           }
       }
       GROUP BY ?abstract
   }
   GRAPH ?g {
       ?abstract void:subset ?versioned .
       ?versioned void:subset [ a conversion:LayerDataset, conversion:MetaDataset ];
           dcterms:modified ?modified;
           void:dataDump ?d
   }
}
GROUP BY ?versioned ?modified
ORDER BY ?versioned ?modified
```
