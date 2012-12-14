When installing shell-based tools, it can often be a pain to deal with getting the right paths and classpaths set for the tool to work properly. I've started using what I call the "situate path pattern" that is a script that you can call from anywhere that returns the path string to concatenate to your existing paths. If none are needed, then an empty string is returned (so , it's idempotent; feel free to do it as often as you need and your path won't get cluttered).

Scripts that apply this situate shell pattern:

PATH:
* https://github.com/timrdf/csv2rdf4lod-automation/blob/master/bin/util/cr-situate-paths.sh
* https://github.com/timrdf/DataFAQs/blob/master/bin/df-situate-paths.sh
* https://github.com/timrdf/plunk/blob/master/bin/pl-situate-classpath.sh

CLASSPATH:
* https://github.com/timrdf/csv2rdf4lod-automation/blob/master/bin/util/cr-situate-classpaths.sh