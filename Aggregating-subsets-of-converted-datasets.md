### Datasets' Conversion Metadata

loaded into `$CSV2RDF4LOD_PUBLISH_SUBSET_VOID_NAMED_GRAPH` (e.g. <http://logd.tw.rpi.edu/vocab/Dataset>)

    PREFIX conversion: <http://purl.org/twc/vocab/conversion/>
    SELECT distinct ?p
    WHERE {
      GRAPH <http://logd.tw.rpi.edu/vocab/Dataset>  {
        <http://logd.tw.rpi.edu/source/nitrd-gov/dataset/nsf_awards/version/2011-Jan-27> ?p ?o
      }
    } order by ?p

    PREFIX conversion: <http://purl.org/twc/vocab/conversion/>
    SELECT distinct ?p
    WHERE {
      GRAPH <http://logd.tw.rpi.edu/source/nitrd-gov/dataset/nsf_awards/version/2011-Jan-27>  {
        ?s ?p ?o
      }
    } order by ?p

### owl:sameAs links

loaded into `$CSV2RDF4LOD_PUBLISH_SUBSET_SAMEAS_NAMED_GRAPH` (e.g. <http://purl.org/twc/vocab/conversion/SameAsDataset>)

### Conversion parameters

loaded into `$CSV2RDF4LOD_PUBLISH_CONVERSION_PARAMS_NAMED_GRAPH` (e.g. <http://purl.org/twc/vocab/conversion/ConversionProcess>)
