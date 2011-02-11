Three types of aggregations are placed in different named graphs for easy access.
All queries shown on this page can be executed at <http://logd.tw.rpi.edu/sparql>. See also [[Querying datasets created by csv2rdf4lod]].

### Datasets' Conversion Metadata

loaded into $[[CSV2RDF4LOD_PUBLISH_SUBSET_VOID_NAMED_GRAPH]] (e.g. <http://logd.tw.rpi.edu/vocab/Dataset>)

    PREFIX conversion: <http://purl.org/twc/vocab/conversion/>
    SELECT distinct ?p
    WHERE {
      GRAPH <http://logd.tw.rpi.edu/vocab/Dataset>  {
        <http://logd.tw.rpi.edu/source/nitrd-gov/dataset/nsf_awards/version/2011-Jan-27> ?p ?o
      }
    } order by ?p

The data is loaded into a named graph named after the dataset:

    PREFIX conversion: <http://purl.org/twc/vocab/conversion/>
    SELECT distinct ?p
    WHERE {
      GRAPH <http://logd.tw.rpi.edu/source/nitrd-gov/dataset/nsf_awards/version/2011-Jan-27>  {
        ?s ?p ?o
      }
    } order by ?p

### owl:sameAs links

loaded into `$CSV2RDF4LOD_PUBLISH_SUBSET_SAMEAS_NAMED_GRAPH` (e.g. <http://purl.org/twc/vocab/conversion/SameAsDataset>)

<http://logd.tw.rpi.edu/query/logd-stat-num-outlinks.sparql>:
    prefix owl: <http://www.w3.org/2002/07/owl#>
    
    SELECT count(*) as ?count
    WHERE {
      graph <http://purl.org/twc/vocab/conversion/SameAsDataset> {
        ?s owl:sameAs ?o
      }
      filter( ! (   regex(str(?s),"^http://logd.tw.rpi.edu*") 
                 && regex(str(?o),"^http://logd.tw.rpi.edu*") )
      )
    }

<http://logd.tw.rpi.edu/query/logd-stat-num-outlinks-govtrack.sparql>:
    prefix owl: <http://www.w3.org/2002/07/owl#>
    
    SELECT count(*) as ?count
    WHERE {
      graph <http://purl.org/twc/vocab/conversion/SameAsDataset> {
        ?s owl:sameAs ?o
      }
      filter(regex(str(?o),"^http://www.rdfabout.com/rdf/usgov*"))
    }

Queries about links to other bubbles in the [LOD cloud](http://richard.cyganiak.de/2007/10/lod/) can be done using the query above and changing the regex:

<http://logd.tw.rpi.edu/query/logd-stat-num-outlinks-geonames.sparql>: `filter(regex(str(?o),"^http://sws.geonames.org*"))`

<http://logd.tw.rpi.edu/query/logd-stat-num-outlinks-dbpedia.sparql>: `filter(regex(str(?o),"^http://dbpedia.org/resource*"))
`

TODO: links among VersionedDataset URIs vs. links between VersionedDataset URIs (b/c of owl:sameAs between layers).

### Conversion Parameters

loaded into `$CSV2RDF4LOD_PUBLISH_CONVERSION_PARAMS_NAMED_GRAPH` (e.g. <http://purl.org/twc/vocab/conversion/ConversionProcess>)

Datasets that promote their properties to [geonames](http://www.geonames.org/ontology/documentation.html):parentFeature:
    prefix geonames:   <http://www.geonames.org/ontology#>
    prefix conversion: <http://purl.org/twc/vocab/conversion/>
    
    select ?dataset count(*) as ?count
    where {
      graph <http://purl.org/twc/vocab/conversion/ConversionProcess> {
        ?dataset conversion:conversion_process [
          conversion:enhancement_identifier ?e;
          conversion:enhance [ 
            conversion:subproperty_of geonames:parentFeature
          ]
        ] 
      }
    }
    group by ?dataset ?e
    order by ?count

Superproperties referenced:
    prefix geonames:   <http://www.geonames.org/ontology#>
    prefix conversion: <http://purl.org/twc/vocab/conversion/>
    
    select distinct ?superproperty
    where {
      graph <http://purl.org/twc/vocab/conversion/ConversionProcess> {
        ?dataset conversion:conversion_process [
          conversion:enhancement_identifier ?e;
          conversion:enhance [ 
            conversion:subproperty_of ?superproperty
          ]
        ] 
      }
    }
    order by ?superproperty

TODO: demonstrate query that accesses dataset's data based on it's enhancement params. Requires a conversion using latest build b/c the enhancement params URI was changed to the actual dataset URI for easier connection.

### See also
Queries using non-subsets of data are at [[Querying datasets created by csv2rdf4lod]].

[[Namespace prefix handling]] for a query.