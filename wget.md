### What we will cover

This page describes some useful wget options. We use http://data.semanticweb.org/dumps/ as an example site to retrieve.

### Let's get to it

Options and what they mean is shown [here](https://github.com/timrdf/plunk/blob/master/instances/web-directories/2source.sh#L24)

```
mkdir -p source && pushd source
   web_directory='blah'
   wget --mirror -e robots=off --no-parent $web_directory
popd
```

If you're just looking for RDF, `wget --mirror -e robots=off -A owl,rdf,ttl,nt,n3 --no-parent $web_directory`

### What is next

Places we use wget:
* [instances/documents/2source.sh](https://github.com/timrdf/plunk/blob/master/instances/documents/2source.sh)
* [instances/web-directories/2source.sh](https://github.com/timrdf/plunk/blob/master/instances/web-directories/2source.sh)