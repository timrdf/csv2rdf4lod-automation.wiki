[up](Conversion process phases)

### What's first?

* [[Conversion process phase: name]]
* [[Conversion process phase: retrieve]]
* [[Conversion process phase: csv-ify]]
* [[Conversion process phase: create conversion trigger]]
* [[Conversion process phase: pull conversion trigger]]
* [[Conversion process phase: tweak enhancement parameters]]

### How do I publish my converted data?

You might have already published it, depending on the state of the [CSV2RDF4LOD_ environment variables](Controlling automation using CSV2RDF4LOD_ environment variables) when you pulled the [conversion trigger](Conversion process phase: create conversion trigger).

Invoking `publish/bin/publish.sh` will perform the aggregation and publishing according to the current values of the [CSV2RDF4LOD_ environment variables](Controlling automation using CSV2RDF4LOD_ environment variables). 

Invoking the other scripts will bypass the state of the environment variables and **just do it**. The naming of the scripts follows the pattern `action`-`source`-`dataset`-`version`.sh.

The following are the most frequently used:

* `publish/bin/publish.sh`
* `publish/bin/virtuoso-load-nitrd-gov-federal_RD_budget_IT-2011-Jan-27.sh`
* `publish/bin/virtuoso-delete-nitrd-gov-federal_RD_budget_IT-2011-Jan-27.sh`
* `publish/bin/ln-to-www-root-nitrd-gov-federal_RD_budget_IT-2011-Jan-27.sh`

These are less used but still a primary focus:

* `publish/bin/lod-materialize-nitrd-gov-federal_RD_budget_IT-2011-Jan-27-void.sh`
* `publish/bin/lod-materialize-nitrd-gov-federal_RD_budget_IT-2011-Jan-27.sh`

These haven't been used in a while (we use a Virtuoso endpoint):

* `publish/bin/tdbloader-nitrd-gov-federal_RD_budget_IT-2011-Jan-27.sh`
* `publish/bin/joseki-config-anterior-nitrd-gov-federal_RD_budget_IT-2011-Jan-27.ttl`
* `publish/bin/4store-nitrd-gov-federal_RD_budget_IT-2011-Jan-27.sh`
* `publish/bin/lod-materialize-apache-nitrd-gov-federal_RD_budget_IT-2011-Jan-27.sh`

### What's next?

Use it!

* Follow linked data
* Grab a dump file off of the web
* Query your SPARQL endpoint