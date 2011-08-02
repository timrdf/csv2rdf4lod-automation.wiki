If you are consuming RDF produced by [csv2rdf4lod-automation](https://github.com/timrdf/csv2rdf4lod-automation/wiki), you should have the option and ability to reproduce that exact RDF **on your own**. 

By using declarative, RDF-encoded [conversion parameters](conversion:Enhancement), we can share a concise description about how to interpret tabular data provided by another source (*without* using custom software). By following the fundamental [[Directory Conventions]] that organize others' data by the source, dataset, and version, anyone can share the skeleton of their collection using version control systems such as svn, git, or mercurial.

When the data skeleton is available in a version control system, anyone can reconstruct the RDF data by checking out the skeleton and having csv2rdf4lod-automation [installed](https://github.com/timrdf/csv2rdf4lod-automation/wiki/Installing-csv2rdf4lod-automation).

The **Linked Open Biomedical Data** project was the first to apply version control to its [csv2rdf4lod data root](csv2rdf4lod-automation data root) and is discussed at <http://code.google.com/p/twc-lobd/>. See [[csv2rdf4lod in use]] for a list of other repositories (SVN, git, etc) that contain [data roots](csv2rdf4lod-automation data root).

### Checking out a single dataset

Although you can check out a single dataset, it should still be situated within the [directory structure](Directory Conventions) that csv2rdf4lod-automation expects. The following pair of commands can be used to fulfill this expectation.

```
mkdir -p source/data-medicare-gov/catalog; 
svn checkout https://scm.escience.rpi.edu/svn/public/logd-csv2rdf4lod/data/source/data-medicare-gov/catalog \\
                                                                           source/data-medicare-gov/catalog
```