$[[CSV2RDF4LOD_HOME]][/bin/util/pcurl.py](https://github.com/timrdf/csv2rdf4lod-automation/blob/master/bin/util/pcurl.py) is [Jim McCusker](tw.rpi.edu/instances/JamesMcCusker)'s reimplemention of [pcurl.sh](https://github.com/timrdf/csv2rdf4lod-automation/wiki/Script:-pcurl.py) to include [[FRBR]] stacks and [HTTP-in-RDF](http://www.w3.org/TR/HTTP-in-RDF10/). He has included it as part of [csv2rdf4lod-automation](https://github.com/timrdf/csv2rdf4lod-automation/wiki).

See the following publications that discuss it:

* [frbr:mccusker2012parallel](https://github.com/timrdf/csv2rdf4lod-automation/wiki/frbr:mccusker2012parallel)
* [frbr:mccusker2012http](https://github.com/timrdf/csv2rdf4lod-automation/wiki/frbr:mccusker2012http)

### Usage

```
bash-3.2$ pcurl.py --help
usage: pcurl.py [--help|-h] [--format|-f xml|turtle|n3|nt] [url ...]

Download a URL and compute Functional Requirements for Bibliographic Resources
(FRBR) stacks using cryptograhic digests for the resulting content.

Refer to http://purl.org/twc/pub/mccusker2012parallel
for more information and examples.

optional arguments:
 url            url to compute a FRBR stack for.
 -h, --help     Show this help message and exit,
 -f, --format   File format for FRBR stacks. One of xml, turtle, n3, or nt.
```

### Example

The following command will retrieve this web page to a file in the current directory, and will include a second file describing its provenance.

```
bash-3.2$ pcurl.py https://github.com/timrdf/csv2rdf4lod-automation/wiki/Script:-pcurl.py
```

The script will save the requested file to the current directory, and a second file encoding its provenance:

```
bash-3.2$ ls
Script:-pcurl.py		Script:-pcurl.py.prov.ttl
```