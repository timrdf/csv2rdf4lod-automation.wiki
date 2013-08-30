### What is first

* A [data root](csv2rdf4lod automation data root) follows some [[directory conventions]] to organize datasets according to the [SDV naming convention](https://github.com/timrdf/csv2rdf4lod-automation/wiki/Conversion-process-phase:-name).
* [[Triggers]] situated within the data root can be invoked to retrieve, transform, and publish new datasets. Triggers can be used to:
    * [automate the creation of new datasets](Automated creation of a new Versioned Dataset)
    * [aggregate subsets of converted datasets](Aggregating subsets of converted datasets)
    * [derived secondary datasets](Secondary Derivative Datasets)

### What we will cover


### Let's get to it

[cr-cron.sh](https://github.com/timrdf/csv2rdf4lod-automation/blob/master/bin/cr-cron.sh)

precedence of plugins:

* vsr-semantic graphic search
* cr-publish-droid

### What is next