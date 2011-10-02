The [International Open Government Data Search](http://logd.tw.rpi.edu/demo/international_dataset_catalog_search) (IOGDS) project developed their own publishing scripts instead of using the publishing scripts provided by [csv2rdf4lod-automation](https://github.com/timrdf/csv2rdf4lod-automation/wiki).

This page is a collection of notes about what they needed that csv2rdf4lod-automation didn't provide, so that we can incorporate it back into the rest of the core automation.

### What they used

IOGDS used the [[directory conventions]] of the [data root](csv2rdf4lod automation data root), they used the [enhancement parameters](https://github.com/timrdf/csv2rdf4lod-automation/wiki/conversion:Enhancement) to specify how to transform scraped CSV to RDF, and they used the [[conversion trigger]] to invoke the core converter. This got them to the point of having per-file RDF conversion results in [manual/](https://github.com/timrdf/csv2rdf4lod-automation/wiki/Conversion-process-phase:-csv-ify) and their aggregations in [publish/](https://github.com/timrdf/csv2rdf4lod-automation/wiki/Conversion-process-phase%3A-publish).

### What they didn't use

IOGDS did not use the conversion cockpits' `publish/bin/publish.sh` to publish into the converted RDF into named graphs named after the VoID datasets' URIs, nor did thet use the Metadataset conventions described in [[Aggregating subsets of converted datasets]]. Instead, they created a [stand-alone php](https://scm.escience.rpi.edu/svn/public/logd-csv2rdf4lod/data/source/logd-iogdc-exec.php) that they placed in the [data root](csv2rdf4lod automation data root): `source/logd-iogdc-exec.php`.

So, the step that they recreated on their own:

```
 conversion results on disk -> conversion results in triple store named graph
```

```
gemini$ cd /work/data-gov/csv2rdf4lod-automation/data/source
gemini$ ./logd-iogdc-exec.php load
```

(This is in the old [data root](csv2rdf4lod automation data root), which has been superseded by `/srv/logd/data/source`)

### What S2S needed

The [[S2S Framework]] needs an OpenSearch web service to obtain data, which is provided by <http://logd.tw.rpi.edu/ws/iogdc/1.1/OGDSearch.php> (gemini:/var/www/html/logd.tw.rpi.edu/ws/iogdc/1.1/OGDSearch.php). The [OpenSearch XML](http://logd.tw.rpi.edu/ws/iogdc/1.1/opensearch.xml) (gemini:/var/www/html/logd.tw.rpi.edu/ws/iogdc/1.1/opensearch.xml) describes the service, which accepts OpenSearch requests and fulfills them by executing SPARQL queries against the [LOGD triple store](http://logd.tw.rpi.edu/sparql).

<http://logd.tw.rpi.edu/ws/iogdc/1.1> is version controlled in <http://data-gov-wiki.googlecode.com/svn/trunk/web/logd.tw.rpi.edu/ws/iogdc/1.1> ([this](http://code.google.com/p/data-gov-wiki/source/browse/#svn%2Ftrunk%2Fweb%2Flogd.tw.rpi.edu%2Fws%2Fiogdc%2F1.1) is a little prettier for navigation) and can be obtained by:

```
svn checkout http://data-gov-wiki.googlecode.com/svn/trunk/web/logd.tw.rpi.edu/ws/iogdc/1.1
```

Besides the primary `OGDSearch.php`, `phpOGDSearch.php` and `phpWebUtil.php` are also "interesting".