Best discussion for this so far is at <http://code.google.com/p/twc-lobd/>.

[[List of SPARQL endpoints containing datasets produced by csv2rdf4lod]] also lists repositories (SVN, git, etc) that contain csv2rdf4lod roots.

e.g. <https://scm.escience.rpi.edu/svn/public/logd-csv2rdf4lod/data/source/> is a [[csv2rdf4lod-automation root]] because its children are organized according to the [[Directory Conventions]].


```
mkdir -p source/data-medicare-gov/catalog; 
svn checkout https://scm.escience.rpi.edu/svn/public/logd-csv2rdf4lod/data/source/data-medicare-gov/catalog \\
                                                                           source/data-medicare-gov/catalog

```