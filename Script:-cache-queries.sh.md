See [[Querying datasets created by csv2rdf4lod]].

__Path:__ `$CSV2RDF4LOD_HOME/bin/util/cache-queries.sh`

### Usage:

    usage: cache-queries.sh <endpoint> [-p {output,format}] [-o {sparql,gvds,xml,exhibit,csv}+] [-q a.sparql b.sparql ...]*
        execute SPARQL queries against an endpoint requesting the given output formats
                -p : the URL parameter name used to request a different output/format.
        default -p : output
                -o : the URL parameter value(s) to request.
        default -o : sparql xml
        default -q : *.sparql *.rq

### Description

Generalized to handle LOGD's SparqlProxy and DBpedia (they use different att-vars to control output).

### Example Usage

```
bash-3.2$ cat types.sparql 
SELECT distinct ?type
WHERE {
  GRAPH <http://logd.tw.rpi.edu/vocab/Dataset>  {
    [] a ?type
  }
} order by ?type
```

```
bash-3.2$ cache-queries.sh http://logd.tw.rpi.edu/sparql -o csv -q types.sparql
types.sparql
  csv
```

