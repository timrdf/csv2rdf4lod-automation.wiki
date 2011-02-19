[up](Conversion process phases)

## What's first?

* [[Installing csv2rdf4lod automation]]
* [[Conversion process phase: name]]
* [[Conversion process phase: retrieve]]

### `source/` vs. `manual/`

As discussed in [[Conversion process phase: retrieve]], the `source/` directory in a [[conversion cockpit]] holds an unmodified copy of the data that you received from the `source` (e.g. `rpi-edu-lebot`, `whitehouse-gov`). If you used [pcurl.sh](https://github.com/timrdf/csv2rdf4lod-automation/wiki/Script:-pcurl.sh), then you also captured the provenance justifying the file on disk as coming from the authoritative URL from which the file came from. You __SHOULD NOT_ modify any of the files that you get from your source. If you need to, make a modified copy in `manual/`.


### How do I csv-ify?

    bash-3-2$ cd ~/Desktop/source/rpi-edu-lebot/exercise-jogging-statistics/version/2011-Jan-24



### What's next?

* [[Conversion process phase: create conversion trigger]]
* [[Conversion process phase: pull conversion trigger]]
* [[Conversion process phase: tweak enhancement parameters]]
* Conversion process phase: pull conversion trigger
* Conversion process phase: tweak enhancement parameters
* ... (rinse and repeat; flavor to taste) ...
* [[Conversion process phase: publish]]