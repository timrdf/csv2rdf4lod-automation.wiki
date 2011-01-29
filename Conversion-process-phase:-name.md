[up](Conversion process phases)

### What's first?

Have csv2rdf4lod [installed](Installing csv2rdf4lod automation)!

### How do I name?

source

dataset

version

e.g. <http://www.uniprot.org/downloads> releases every four weeks.

http://logd.tw.rpi.edu/lab/faq/what_conventions_should_we_use_when_choosing_conversionsource_identifier_conversiondataset_identifier_and_conversionversion_identifier

Consistent naming conventions makes working with our data easier.<br>
For all identifiers:

    * Use lower case
    * Replace spaces with underscores

conversion:source_identifier

    * Reuse DNS name for the organization, ignoring all non-organization identifying fragments such as "www", "www2", etc.

conversion:dataset_identifier

    * Reuse the source organization's identifier for the dataset whenever possible.
    * If none given, construct a clear descriptive name based on the web pages' descriptions of the dataset.

conversion:version_identifier

    * see http://logd.tw.rpi.edu/node/4144


This design paradigm is used in [[Directory Conventions]]

### What's next?

* [[Conversion process phase: retrieve]]
* [[Conversion process phase: csv-ify]]
* [[Conversion process phase: create conversion trigger]]
* [[Conversion process phase: pull conversion trigger]]
* [[Conversion process phase: tweak enhancement parameters]]
* Conversion process phase: pull conversion trigger
* Conversion process phase: tweak enhancement parameters
* ... (rinse and repeat; flavor to taste) ...
* [[Conversion process phase: publish]]