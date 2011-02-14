[up](Conversion process phases)

## What's first?

* [[Installing csv2rdf4lod automation]]
* [[Conversion process phase: name]]
* [[Conversion process phase: retrieve]]
* [[Conversion process phase: csv-ify]]

### How do I create my conversion trigger?

Create your conversion trigger from within your [[conversion cockpit]].

First, go into one of your conversion cockpits:

    bash-3-2$ cd ~/Desktop/source/rpi-edu-lebot/exercise-jogging-statistics/version/2011-Jan-24
    bash-3-2$ ls
    source/
    manual/

Then create the conversion trigger:

    bash-3-2$ cr-create-convert-sh.sh -w source/*.csv

And see that it is there:

    bash-3-2$ ls
    source/
    manual/
    convert-exercise-jogging-statistics.sh

Itching to pull it? Check out the next phase.

### What's next?

* [[Conversion process phase: pull conversion trigger]]
* [[Conversion process phase: tweak enhancement parameters]]
* Conversion process phase: pull conversion trigger
* Conversion process phase: tweak enhancement parameters
* ... (rinse and repeat; flavor to taste) ...
* [[Conversion process phase: publish]]