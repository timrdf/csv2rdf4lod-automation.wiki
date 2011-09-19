This page is about our submission to [IEEE Intelligent Systems Special Issue on Linked Open Government Data](http://www.computer.org/portal/web/computingnow/iscfp2), which applies [[FRBR]] and cryptographic digests to address some [[provenance]] challenges when integrating data with tools like [csv2rdf4lod-automation](https://github.com/timrdf/csv2rdf4lod-automation/wiki). This page has a [purl](http://purl.org/twc/pub/mccusker2012parallel).

### Tools

$[[CSV2RDF4LOD_HOME]][/bin/util/pcurl.py](https://github.com/timrdf/csv2rdf4lod-automation/blob/master/bin/util/pcurl.py):

```
<still no usage>
```

$[[CSV2RDF4LOD_HOME]][/bin/util/fstack.py](https://github.com/timrdf/csv2rdf4lod-automation/blob/master/bin/util/fstack.py):

```
bash-3.2$ fstack.py -h
usage: fstack.py [--help|-h] [--stdout|-c] [--format|-f xml|turtle|n3|nt] [-] [file ...]

Compute Functional Requirements for Bibliographic Resources (FRBR) stacks using cryptograhic digests.

optional arguments:
 file           file to compute a FRBR stack for.
 -              read content from stdin and print FRBR stack to stdout.
 -h, --help     Show this help message and exit,
 -c, --stdout   Print frbr stacks to stdout.
 -f, --format   File format for FRBR stacks. One of xml, turtle, n3, or nt.
```
