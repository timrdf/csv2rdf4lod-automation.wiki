[up](Conversion process phases)

### What's first?

* [[Conversion process phase: name]]
* [[Conversion process phase: retrieve]]
* [[Conversion process phase: csv-ify]]
* [[Conversion process phase: create conversion trigger]]
* [[Conversion process phase: pull conversion trigger]]

### How do I convert data?

Hop into your [[conversion cockpit]] and pull the conversion trigger:

    bash-3-2$ cd ~/Desktop/source/rpi-edu-lebot/exercise-jogging-statistics/version/2011-Jan-24
    bash-3-2$ ./exercise-jogging-statistics.sh
    bash-3-2$ ls automatic/

That creates a bunch of Turtle in `automatic/`. Pulling the trigger again will not do anything because it knows that things are up to date and the enhancement conversion is not ready. You'll need to tweak enhancement parameters first...

### What's next?

* [[Conversion process phase: tweak enhancement parameters]]
* Conversion process phase: pull conversion trigger
* ... (rinse and repeat; flavor to taste) ...
    * [[Conversion process phase: tweak enhancement parameters]]
    * Conversion process phase: pull conversion trigger
* [[Conversion process phase: publish]]