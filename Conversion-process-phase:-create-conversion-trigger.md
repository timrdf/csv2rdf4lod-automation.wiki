<center>csv2rdf4lod-automation is licensed under the [Apache License, Version 2.0](https://github.com/timrdf/csv2rdf4lod-automation/wiki/License)</center>

[up](Conversion process phases)

## What's first?

* [[Installing csv2rdf4lod automation]]
* [[Conversion process phase: name]]
* [[Conversion process phase: retrieve]]
* [[Conversion process phase: csv-ify]]

### How do I create my conversion trigger?

Create your conversion trigger by going into one of your [[conversion cockpit]]s:

    bash-3-2$ cd ~/Desktop/source/rpi-edu-lebot/exercise-jogging-statistics/version/2011-Jan-24

Check that you are in the right place (conversion cockpits always have these directories):

    bash-3-2$ ls
    source/
    manual/

Then create the conversion trigger (`-w` stands for _write to disk_) by pointing to all CSVs that you want to convert:

    bash-3-2$ cr-create-convert-sh.sh -w source/*.csv

Next, see the new [[conversion trigger]] `convert-*.sh` shell script:

    bash-3-2$ ls
    source/
    manual/
    convert-exercise-jogging-statistics.sh

Itching to pull it? Check out the next phase.

__NOTE:__ If you had to [csv-ify](Conversion process phase: csv ify) the files in `source/`, then you should have put your results in `manual/` and can create your conversion trigger pointing to the files in `manual/` instead of `source/`:

    bash-3-2$ cr-create-convert-sh.sh -w manual/*.csv

### Can I provide the delimiter when I create the conversion trigger?

Yup:

An example from [Example: EPA's Enforcement & Compliance History Online (ECHO)](https://github.com/timrdf/csv2rdf4lod-automation/wiki/Example:-EPA%27s-Enforcement-&-Compliance-History-Online-%28ECHO%29):

```
cr-create-convert-sh.sh -w --delimiter \| source/ICP01.TXT
```

will include:

```
#/bin/bash
...
cellDelimiter=\|                   # ONLY one character
```

which is used to populate the [[conversion:delimits_cell]] triple during the raw and enhancement template construction:

```
@prefix conversion: <http://purl.org/twc/vocab/conversion/>
...
   conversion:conversion_process [
    ...
      conversion:delimits_cell "|";
```

To specify tab delimiters, use:

```
cr-create-convert-sh.sh -w --delimiter '\t'  source/gene2ensembl
```

### What's next?

* [[Conversion process phase: pull conversion trigger]]
* ... (rinse and repeat; flavor to taste) ...
    * [[Conversion process phase: tweak enhancement parameters]]
    * Conversion process phase: pull conversion trigger
* [[Conversion process phase: publish]]
