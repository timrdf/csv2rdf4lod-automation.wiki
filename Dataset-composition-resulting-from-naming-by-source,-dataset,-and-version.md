<p>
After checking out the live LOGD <a href="http://logd.tw.rpi.edu/twc-logd">Data Description and Statistics</a>, we encourage you to start exploring TWC's <a href="http://logd.tw.rpi.edu/">Linking Open Government Data</a> using the <a href="http://logd.tw.rpi.edu/sparql">LOGD SPARQL endpoint</a>.
</p>

For more specific types of queries, see <a href="http://logd.tw.rpi.edu/tutorial/example_logd_dataset_queries">
Example LOGD dataset queries</a>.

Understanding the void:subset hierarchy
==
The <a href="http://logd.tw.rpi.edu/sparql">LOGD SPARQL endpoint</a> has three special named graphs:

- <a href="http://logd.tw.rpi.edu/vocab/Dataset">http://logd.tw.rpi.edu/vocab/Dataset</a> contains information about the LOGD datasets that was asserted during conversion to RDF. This includes the <a href="http://vocab.deri.ie/void">VoID</a> subset hierarchy and dataDumps, <a href="http://sw.joanneum.at/scovo/schema.html">SCOVO</a> triple counts, references to (and definitions of) the predicates and classes used, and some <a href="http://inference-web.org/wiki/Publications">PML</a> justifications tracing the provenance of the tabular conversions to RDF. 
- <a href="http://purl.org/twc/vocab/conversion/MetaDataset">http://purl.org/twc/vocab/conversion/MetaDataset</a> contains information about datasets obtained from other sources. For example, it includes data.gov's Dataset 92 because it describes the rest of data.gov's offerings. A second dataset is TWC's own data catalog that describes similar aspects for datasets from other sources.
- <a href="http://purl.org/twc/vocab/conversion/SameAsDataset">http://purl.org/twc/vocab/conversion/SameAsDataset</a> contains owl:sameAs links among entities within the LOGD datasets as well as into <a href="http://dbpedia.org/About">DBPedia</a>, <a href="http://www.geonames.org/ontology/">Geonames</a>, and <a href="http://www.govtrack.us/">GovTrack</a>. All of the links are co-located in a single graph to help explore the interconnectivity of the LOGD datasets.

In addition to these special named graphs, there are many named graphs that fall into four categories. These categories are listed in order of size and correspond to their level within the void:subset hierarchy:

- <strong>(unversioned) Dataset named graphs</strong> contain all of the data triples and all of the metadata for an (unversioned) Dataset. An (unversioned) Dataset incorporates all Versioned Datasets that have been created for it. An example instance of an (unversioned) Dataset is <a href="http://logd.tw.rpi.edu/source/whitehouse-gov/dataset/visitor-records">http://logd.tw.rpi.edu/source/whitehouse-gov/dataset/visitor-records</a>. The (unversioned) Dataset name graph is populated with zero or more of its (unversioned) Datasets as needed. We accept requests to populate the (unversioned) Dataset named graphs in the LOGD triple store.

- <strong>Versioned Dataset named graphs</strong> contain all of the data triples and all of the metadata for a Versioned Dataset. A Versioned Dataset incorporates all data triples and metadata from the layers (e.g. "raw", "e1") that have been created for it. Versioned Datasets exist for each (unversioned) Dataset. Two example instances of a Versioned Dataset are <a href="http://logd.tw.rpi.edu/source/whitehouse-gov/dataset/visitor-records/version/0510">http://logd.tw.rpi.edu/source/whitehouse-gov/dataset/visitor-records/version/0510</a> and <a href="http://logd.tw.rpi.edu/source/whitehouse-gov/dataset/visitor-records/version/0810">http://logd.tw.rpi.edu/source/whitehouse-gov/dataset/visitor-records/version/0810</a>, corresponding to the May and August releases of the <a href="http://www.whitehouse.gov/briefing-room/disclosures/visitor-records">White House Visitor Access Records</a>. The LOGD triple store is populated with Versioned Datasets as needed. Requests to do so are accepted.

- <strong>Layer Dataset named graphs</strong> contain all data triples and all of the metadata for a Layer Dataset. The two most popular Layer Datasets are the "raw" and "e1" layers, while additional enhancements would provide layers "e2", "e3", etc. The term <i>layer</i> is used to reflect the parallel predicates that layer additional descriptions on top of the same entities within the dataset -- each layer provides a new set of predicates that enables backward compatibility and incremental adoption. Layer Datasets exist for each Version of a Dataset. Three example instances of a Layered Dataset include <a href="http://logd.tw.rpi.edu/source/whitehouse-gov/dataset/visitor-records/version/0510/conversion/raw">http://logd.tw.rpi.edu/source/whitehouse-gov/dataset/visitor-records/version/0510/conversion/raw</a>, <a href="http://logd.tw.rpi.edu/source/whitehouse-gov/dataset/visitor-records/version/0510/conversion/enhancement/1">http://logd.tw.rpi.edu/source/whitehouse-gov/dataset/visitor-records/version/0510/conversion/enhancement/1</a>, and <a href="http://logd.tw.rpi.edu/source/whitehouse-gov/dataset/visitor-records/version/0810/conversion/raw">http://logd.tw.rpi.edu/source/whitehouse-gov/dataset/visitor-records/version/0810/conversion/raw</a>. The LOGD triple store is populated with Layer Datasets as needed. Requests to do so are accepted.

- <strong>Dataset Sample named graphs</strong> are the smallest type of named graph. They contain a subset of the data triples and all of the metadata for a Layer Dataset. This subset is intended to provide quick access for overview and/or survey analysis applications.  Sample Datasets exist for each Layer of each Version of a Dataset. Three example instances of Dataset Sample include <a href="http://logd.tw.rpi.edu/source/whitehouse-gov/dataset/visitor-records/version/0510/conversion/raw/subset/sample">http://logd.tw.rpi.edu/source/whitehouse-gov/dataset/visitor-records/version/0510/conversion/raw/subset/sample</a>, <a href="http://logd.tw.rpi.edu/source/whitehouse-gov/dataset/visitor-records/version/0510/conversion/enhancement/1/subset/sample">http://logd.tw.rpi.edu/source/whitehouse-gov/dataset/visitor-records/version/0510/conversion/enhancement/1/subset/sample</a>, and <a href="http://logd.tw.rpi.edu/source/whitehouse-gov/dataset/visitor-records/version/0810/conversion/raw/subset/sample">http://logd.tw.rpi.edu/source/whitehouse-gov/dataset/visitor-records/version/0810/conversion/raw/subset/sample</a>. The LOGD triple store is populated with all available Dataset Samples.

<img src="http://logd.tw.rpi.edu/images/diagram/tutorial-csv2rdf4lod-void-hierarchy.png" width="700px"/>

----

The following queries can be used at <a href="http://logd.tw.rpi.edu/sparql">http://logd.tw.rpi.edu/sparql</a> to find and describe datasets.

How up to date are the dataset descriptions?
==
<blockcode language="sql" linenumbers="none">
prefix dcterms:    <http://purl.org/dc/terms/>
prefix void:       <http://rdfs.org/ns/void#>
prefix conversion: <http://purl.org/twc/vocab/conversion/>
prefix logd:       <http://logd.tw.rpi.edu/vocab/>

SELECT *
WHERE {    
  graph logd:Dataset {      
    logd:Dataset dcterms:modified ?modified .
  }  
}
</blockcode>
 
How do the datasets fit into the void:subset hierarchy?
==
<blockcode language="sql" linenumbers="none">

prefix conversion: <http://purl.org/twc/vocab/conversion/>
prefix void:          <http://rdfs.org/ns/void#>

select distinct ?dataset ?subdataset ?size ?dump 
where { 
  graph <http://logd.tw.rpi.edu/vocab/Dataset> {  
                 ?dataset a void:Dataset . 
      optional { ?dataset void:subset ?subdataset } 
      optional { ?subdataset conversion:num_triples ?size } 
      optional { ?subdataset void:dataDump          ?dump } 
  } 
} order by ?dataset ?subdataset 

</blockcode>

What (unversioned) datasets are at the roots of the void:subset hierarchies?
==
<blockcode language="sql" linenumbers="none">
prefix foaf:       <http://xmlns.com/foaf/0.1/>
prefix dcterms:    <http://purl.org/dc/terms/>
prefix void:       <http://rdfs.org/ns/void#>
prefix conversion: <http://purl.org/twc/vocab/conversion/>
 
SELECT DISTINCT ?source_id ?source_homepage ?dataset_id ?dataset_homepage ?dataset max(?modified) AS ?lastModified
WHERE {    
  graph <http://logd.tw.rpi.edu/vocab/Dataset> {      
    ?dataset a conversion:Dataset;
             void:subset [ a conversion:VersionedDataset ] ;
             conversion:dataset_identifier ?dataset_id;
             dcterms:modified              ?modified ;
             dcterms:source                ?organization .
    ?organization a foaf:Agent;
                  dcterms:identifier ?source_id .
  }
  graph ?meta {
    ?meta a conversion:MetaDataset .
    optional{ ?organization foaf:homepage ?source_homepage  }
    #exceeds execution time threshold: optional{ ?dataset      foaf:homepage ?dataset_homepage }
  }  
} ORDER BY ?dataset
</blockcode>

How many verbatim conversions are there?
==
<blockcode language="sql" linenumbers="none">
prefix foaf:       <http://xmlns.com/foaf/0.1/>
prefix dcterms:    <http://purl.org/dc/terms/>
prefix void:       <http://rdfs.org/ns/void#>
prefix conversion: <http://purl.org/twc/vocab/conversion/>
 
SELECT count(?dataset)
WHERE {    
  graph <http://logd.tw.rpi.edu/vocab/Dataset> {      
    ?dataset a conversion:LayerDataset; 
             conversion:conversion_identifier "raw" .
  }
}
</blockcode>

What datasets are part of the LOD cloud?  
==
<blockcode language="sql" linenumbers="none">
prefix void:       <http://rdfs.org/ns/void#>
prefix conversion: <http://purl.org/twc/vocab/conversion/>
 
SELECT DISTINCT ?dataset ?dump  
WHERE {    
  graph <http://logd.tw.rpi.edu/vocab/Dataset> {  
    ?dataset a conversion:Dataset;
             void:subset [ a conversion:SameAsDataset; 
                           void:dataDump ?dump ] 
  }  
}   
</blockcode>

What dataset samples are there, and which are loaded in the triple store?
==
<blockcode language="sql" linenumbers="none">
prefix dcterms:    <http://purl.org/dc/terms/>
prefix void:       <http://rdfs.org/ns/void#>
prefix conversion: <http://purl.org/twc/vocab/conversion/>

SELECT DISTINCT ?source_id ?dataset_id ?version_id ?layer_id ?sample_uri ?dump_file ?created_date ?loaded_boolean
WHERE {
  graph <http://logd.tw.rpi.edu/vocab/Dataset> {
    ?dataset
       a conversion:Dataset;
       conversion:source_identifier  ?source_id;
       conversion:dataset_identifier ?dataset_id;

       void:subset [ a conversion:VersionedDataset;
                     conversion:version_identifier ?version_id;

                     void:subset [ a conversion:LayerDataset;
                                   conversion:conversion_identifier ?layer_id;
                                   dcterms:created                  ?created_date;
                                   void:subset ?sample_uri ]
                   ] .
    ?sample_uri a conversion:DatasetSample;
                void:dataDump ?dump_file .
  }
  optional {
    graph ?sample_uri {
       ?sample_uri a ?loaded_boolean .
       filter(?loaded_boolean = void:Dataset)
    }
  }
} ORDER BY ?source_id ?dataset_id ?version_id ?layer_id
</blockcode>


What datasets are from "data-gov"?  
==
<blockcode language="sql" linenumbers="none">
prefix void:       <http://rdfs.org/ns/void#>
prefix conversion: <http://purl.org/twc/vocab/conversion/>

select distinct ?dataset
where {
  graph <http://logd.tw.rpi.edu/vocab/Dataset> {
    ?dataset a conversion:Dataset;
    conversion:source_identifier "data-gov" .
  }
}</blockcode>

What Datasets are at the root of the void:subset hierarchy?  
==
<blockcode language="sql" linenumbers="none">
prefix void:       <http://rdfs.org/ns/void#>
prefix conversion: <http://purl.org/twc/vocab/conversion/>

select *
WHERE {
  graph <http://logd.tw.rpi.edu/vocab/Dataset> {
    ?dataset a conversion:Dataset;
             void:subset [ a conversion:VersionedDataset ] .
  }
}
</blockcode>

What VoID data subsets are within data-gov's dataset 1008?
==
<blockcode language="sql" linenumbers="none">
prefix conversion: <http://purl.org/twc/vocab/conversion/>
prefix void:       <http://rdfs.org/ns/void#>

select distinct ?dataset ?subdataset ?size ?dump  
where {   
  graph <http://logd.tw.rpi.edu/vocab/Dataset> {    
    ?dataset a void:Dataset ; 
             conversion:source_identifier "data-gov"; 
             conversion:dataset_identifier "1008" .
    optional { ?dataset    void:subset            ?subdataset }    
    optional { ?subdataset conversion:num_triples ?size }    
    optional { ?subdataset void:dataDump          ?dump }  
  }  
} order by ?dataset ?subdataset 
</blockcode>

Is data.gov's dataset 8 loaded in the sparql endpoint?
==
<blockcode language="sql" linenumbers="none">
prefix void:       <http://rdfs.org/ns/void#>
prefix conversion: <http://purl.org/twc/vocab/conversion/>

ASK
WHERE {
  graph <http://logd.tw.rpi.edu/vocab/Dataset> {
               ?dataset a void:Dataset;
                        conversion:source_identifier  "data-gov";
                        conversion:dataset_identifier "8" .
    optional { ?dataset void:subset ?subdataset }

    optional { ?NOPARENT void:subset ?dataset }
    filter(!bound(?NOPARENT))
  }
  graph ?dataset {
     [] a []
  }
} 
</blockcode>

Is the raw sample loaded?
==
<blockcode language="sql" linenumbers="none">
prefix ov:         <http://open.vocab.org/terms/>

ask
WHERE {
  graph <http://logd.tw.rpi.edu/source/data-gov/dataset/1623/version/1st-anniversary/conversion/raw/subset/sample> {
     [] ov:csvRow ?row
  }
}
</blockcode>

Is the first enhancement sample loaded?
==
<blockcode language="sql" linenumbers="none">
prefix ov:         <http://open.vocab.org/terms/>

ask
WHERE {
  graph <http://logd.tw.rpi.edu/source/data-gov/dataset/1623/version/1st-anniversary/conversion/e1/subset/sample> {
     [] ov:csvRow ?row
  }
}
</blockcode>

What predicates do the datasets use?
== 
<blockcode language="sql" linenumbers="none">
prefix conversion: <http://purl.org/twc/vocab/conversion/>

select distinct ?dataset ?predicate
where {
  graph <http://logd.tw.rpi.edu/vocab/Dataset> {
    ?dataset conversion:uses_predicate ?predicate
  }
}
</blockcode>

Datasets with wgs:lat
==
<blockcode language="sql" linenumbers="none">
prefix wgs:        <http://www.w3.org/2003/01/geo/wgs84_pos#>
prefix conversion: <http://purl.org/twc/vocab/conversion/>
prefix void:       <http://rdfs.org/ns/void#>

select distinct ?g 
where { 
  graph ?g { 
    ?s wgs:lat ?lat 
  } 
}
</blockcode> 


3-level vs. 4-level void:subset hierarchy (cf. single vs. multiple CSVs)
==
Datasets comprising only one CSV create a 3-level hierarchy, while datasets comprising more than one CSV create a 4-level hierarchy.
Query for all unversioned datasets

<blockcode language="sql" linenumbers="none">
prefix void:       <http://rdfs.org/ns/void#>
prefix conversion: <http://purl.org/twc/vocab/conversion/>

select distinct ?unversioned
where {
  graph <http://logd.tw.rpi.edu/vocab/Dataset> {
    {
      # Unversioned datasets with single CSV
      ?unversioned void:subset            ?versioned .
      ?versioned   void:subset            ?layer     .
      ?layer       conversion:num_triples ?triples ;
                   void:dataDump          ?dump      .
    }
    union
    {
      # Unversioned datasets with multiple CSVs
      ?unversioned     void:subset            ?versioned       .
      ?versioned       void:subset            ?layer           .
      ?layer           void:dataDump          ?dump ;
                       void:subset            ?multi_component .
      ?multi_component conversion:num_triples ?triples         .
    }
  }
} order by ?unversioned 
</blockcode>

 Same as above:
===

<blockcode language="sql" linenumbers="none">
prefix void:       <http://rdfs.org/ns/void#>
prefix conversion: <http://purl.org/twc/vocab/conversion/>

select count(distinct ?unversioned)
where {
  graph <http://logd.tw.rpi.edu/vocab/Dataset> {
    { # Unversioned datasets with single CSV
      ?unversioned void:subset [ 
                        void:subset [ 
                             conversion:num_triples ?triples ;
                             void:dataDump          ?dump     
                        ]
                   ]
    }
    union
    { # Unversioned datasets with a multiple CSVs
      ?unversioned void:subset [
                        void:subset [ 
                             void:dataDump ?dump ;
                             void:subset [
                                  conversion:num_triples ?triples 
                             ]
                        ]
                   ]
    }
  }
} 
</blockcode>
(see http://data-gov.tw.rpi.edu/wiki/URI_design_for_RDF_conversion_of_CSV-based_data#VoID_descriptions  for a diagram illustrating the different VoID hierarchies between single- and multi-CSV datasets.)  

A 3-level example with explicit names
==
<blockcode language="sql" linenumbers="none">
prefix void:       <http://rdfs.org/ns/void#>
prefix conversion: <http://purl.org/twc/vocab/conversion/>
select ?p ?o
where {
  graph <http://logd.tw.rpi.edu/vocab/Dataset> {
    <http://logd.tw.rpi.edu/source/data-gov/dataset/1008>
        void:subset <http://logd.tw.rpi.edu/source/data-gov/dataset/1008/version/2010-Jul-21> .

    <http://logd.tw.rpi.edu/source/data-gov/dataset/1008/version/2010-Jul-21>
        void:subset <http://logd.tw.rpi.edu/source/data-gov/dataset/1008/version/2010-Jul-21/conversion/raw> .

    <http://logd.tw.rpi.edu/source/data-gov/dataset/1008/version/2010-Jul-21/conversion/raw> ?p ?o .
  }
}
</blockcode>

A 4-level example with explicit names
==
<blockcode language="sql" linenumbers="none">
prefix void:       <http://rdfs.org/ns/void#>
prefix conversion: <http://purl.org/twc/vocab/conversion/>
select ?p ?o
where {
  graph <http://logd.tw.rpi.edu/vocab/Dataset> {
    <http://logd.tw.rpi.edu/source/data-gov/dataset/1033>
        void:subset <http://logd.tw.rpi.edu/source/data-gov/dataset/1033/version/1st-anniversary> .
    <http://logd.tw.rpi.edu/source/data-gov/dataset/1033/version/1st-anniversary>
        void:subset <http://logd.tw.rpi.edu/source/data-gov/dataset/1033/version/1st-anniversary/conversion/raw> .
    <http://logd.tw.rpi.edu/source/data-gov/dataset/1033/version/1st-anniversary/conversion/raw>
        void:subset <http://logd.tw.rpi.edu/source/data-gov/dataset/1033/FM_FACILITY_FILE/version/1st-anniversary/conversion/raw> .
    <http://logd.tw.rpi.edu/source/data-gov/dataset/1033/FM_FACILITY_FILE/version/1st-anniversary/conversion/raw> ?p ?o
  }
}   
</blockcode>

All dump files and their triple counts of an (unversioned) Dataset
==
<blockcode language="sql" linenumbers="none">
prefix void:       <http://rdfs.org/ns/void#>
prefix conversion: <http://purl.org/twc/vocab/conversion/>

SELECT ?dataDump sum(?num_triples) as ?triples
WHERE {
  graph <http://logd.tw.rpi.edu/vocab/Dataset> {

    <http://logd.tw.rpi.edu/source/data-gov/dataset/1008> 
      void:subset [
        a conversion:VersionedDataset;
        void:subset ?layer ] .

    {
      ?layer conversion:num_triples ?num_triples;
             void:dataDump          ?dataDump.
    }
    UNION
    {
      ?layer void:dataDump ?dataDump;
             void:subset   ?multiple_table .

      ?multiple_table conversion:num_triples ?num_triples .
    }
  }
}
</blockcode>
Getting a dump file of a sample subset of a dataset
==

<blockcode language="sql" linenumbers="none">
prefix conversion: <http://purl.org/twc/vocab/conversion/>
prefix void:       <http://rdfs.org/ns/void#>
select distinct ?dataset ?versionedDataset ?layerDataset ?sample ?dump
where {
  graph <http://logd.tw.rpi.edu/vocab/Dataset> {
    ?dataset          void:subset ?versionedDataset .
    ?versionedDataset a conversion:VersionedDataset;
                      void:subset ?layerDataset .
    ?layerDataset     a conversion:LayerDataset;
                      void:subset ?sample .
    ?sample           a conversion:DatasetSample;
                      void:dataDump ?dump .
  }
} order by ?dataset ?versionedDataset ?layerDataset ?sample
</blockcode>
 
Getting a dump file of a sample subset of a dataset (#2)
==
<blockcode language="sql" linenumbers="none">
prefix conversion: <http://purl.org/twc/vocab/conversion/>
prefix void:       <http://rdfs.org/ns/void#>
SELECT DISTINCT ?source_id ?dataset_id ?sample ?dump
WHERE {
  graph <http://logd.tw.rpi.edu/vocab/Dataset> {
    ?sample a conversion:DatasetSample;
            conversion:source_identifier   ?source_id;
            conversion:dataset_identifier  ?dataset_id;
            conversion:version_identifier "1st-anniversary";
            void:dataDump ?dump .
  }
} ORDER BY ?sample
</blockcode>
Attributes on Datasets with void:dataDumps
==
<blockcode language="sql" linenumbers="none">
prefix dcterms:    <http://purl.org/dc/terms/>
prefix void:          <http://rdfs.org/ns/void#>
prefix conversion: <http://purl.org/twc/vocab/conversion/>
 
SELECT *
WHERE {    
  graph <http://logd.tw.rpi.edu/vocab/Dataset> {      
    {?dataset a conversion:LayerDataset; void:dataDump ?dump }
   optional { ?dataset conversion:source_identifier ?source_id }
   optional { ?dataset conversion:dataset_identifier ?dataset_id }
   optional { ?dataset conversion:dataset_version ?version_id }
  }  
}
</blockcode>

Counts of datasets with different sets of attributes
==
<blockcode language="sql" linenumbers="none">
prefix dcterms:    <http://purl.org/dc/terms/>
prefix void:          <http://rdfs.org/ns/void#>
prefix conversion: <http://purl.org/twc/vocab/conversion/>
 
SELECT count(distinct ?dataset1) as ?dumps 
           count(distinct ?dataset2) as ?to_source 
           count(distinct ?dataset3) as ?to_dataset 
           count(distinct ?dataset4) as ?to_version
WHERE {    
  graph <http://logd.tw.rpi.edu/vocab/Dataset> {      
    {?dataset1 void:dataDump ?dumpfile}
    union

    {?dataset2 void:dataDump ?dumpfile; conversion:source_identifier ?source_id}
    union
           
     {?dataset3 void:dataDump ?dumpfile; conversion:source_identifier ?source_id; conversion:dataset_identifier ?dataset_id}
   union

    {?dataset4 void:dataDump ?dumpfile; conversion:source_identifier ?source_id; conversion:dataset_identifier ?dataset_id; conversion:dataset_version ?version_id}
  }  
}
</blockcode>

Datasets (intentionally) without a version
==
<blockcode language="sql" linenumbers="none">
prefix dcterms:    <http://purl.org/dc/terms/>
prefix void:          <http://rdfs.org/ns/void#>
prefix conversion: <http://purl.org/twc/vocab/conversion/>
 
SELECT distinct ?dataset3
WHERE {    
  graph <http://logd.tw.rpi.edu/vocab/Dataset> {      
     ?dataset3 void:dataDump ?dumpfile; conversion:source_identifier ?source_id; conversion:dataset_identifier ?dataset_id .
    optional{?dataset3 conversion:dataset_version ?version_id}
    filter(!bound(?version_id))
  }  
} order by ?dataset3
</blockcode>




What types are instances of void:Dataset?
==
<blockcode language="sql" linenumbers="none">
prefix conversion: <http://purl.org/twc/vocab/conversion/>
prefix void:          <http://rdfs.org/ns/void#>

SELECT DISTINCT ?type
WHERE {
  graph <http://logd.tw.rpi.edu/vocab/Dataset> {  
     ?dataset a void:Dataset ; a ?type .
  }
} order by ?type
</blockcode>

### Historical note

* This was originally developed on [LOGD's site](http://logd.tw.rpi.edu/tutorial/How_to_find_datasets_using_the_LOGD_sparql_endpoint)