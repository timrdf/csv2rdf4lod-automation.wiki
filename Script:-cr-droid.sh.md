[cr-droid.sh](https://github.com/timrdf/csv2rdf4lod-automation/blob/master/bin/util/cr-droid.sh) came out of the work at https://github.com/timrdf/prizms/wiki/PRONOM.

It is used within csv2rdf4lod by:

* [bin/cr-create-versioned-dataset-dir.sh](https://github.com/timrdf/csv2rdf4lod-automation/blob/master/bin/cr-create-versioned-dataset-dir.sh#L161) runs cr-droid.sh when it retrieves a file for a new version of a dataset.
* [bin/dataset/cr-aggregate-droid.sh](https://github.com/timrdf/csv2rdf4lod-automation/blob/master/bin/dataset/cr-aggregate-droid.sh#L67) runs cr-droid.sh for any retrievals that haven't had it done, so that it can aggregate them.

Overall, we haven't seen many good results from the DROID tool ([homepage](http://www.nationalarchives.gov.uk/information-management/our-services/dc-file-profiling-tool.htm)). The [GitHub issues](https://github.com/digital-preservation/droid/issues) often report "*sorry, we're not developing it at the moment, so we can't address this*." But we keep hope.

### Nov 2017 Revisit

Documentation and build process is still poor.

* [README on GitHub](https://github.com/digital-preservation/droid)
* [Another README on Github](https://github.com/digital-preservation/droid/blob/master/droid-binary/bin/Running%20DROID.txt)
* [Command Line documentation available in GUI](https://github.com/digital-preservation/droid/blob/master/droid-help/src/main/resources/Web%20pages/Command%20line%20control.html)
* Homepage at: http://digital-preservation.github.io/droid/
* http://www.nationalarchives.gov.uk/information-management/manage-information/preserving-digital-records/droid/
* http://www.nationalarchives.gov.uk/documents/information-management/droid-user-guide.pdf

Submitted [Including file hash in command line profiling](https://github.com/digital-preservation/droid/issues/193)
