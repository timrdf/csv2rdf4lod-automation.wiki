[up](Conversion process phases)

### What's first?

* [[Installing csv2rdf4lod automation]]
* [[Conversion process phase: name]]
* [[Conversion process phase: retrieve]]
* [[Conversion process phase: csv-ify]]
* [[Conversion process phase: create conversion trigger]]
* [[Conversion process phase: pull conversion trigger]]

### How to tweak enhancement parameters.

When you pulled the conversion trigger the first time, the automation created the initial verbatim interpretations as RDF Turtle files in `automatic/`. It also saw that you didn't have any enhancement parameters available for each file you converted, so it created a template for you in `manual/`.

    $bash cd ~/Desktop/source/SSS/DDD/version/VVV
    $bash vi manual/some.e1.params.ttl
    <change an enhancement>
    :wq

[[conversion:Enhancement]] shows the most popular changes that you can specify.

    ./convert

### What's next?

* [[Conversion process phase: pull conversion trigger]]
* ... (rinse and repeat; flavor to taste) ...
    * Conversion process phase: tweak enhancement parameters
    * Conversion process phase: pull conversion trigger
* [[Conversion process phase: publish]]