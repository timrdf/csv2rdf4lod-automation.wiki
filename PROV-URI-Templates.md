### prov:Quotation

For [prov:Quotation](http://www.w3.org/TR/prov-o/#Quotation), we hash the URL quoted and append a hierarchical form of the date quoted:

[cache-queries.sh's quotation=](https://github.com/timrdf/csv2rdf4lod-automation/blob/master/bin/util/cache-queries.sh#L229)

```
bash-3.2$ dateInXSDDateTime.sh --uri-path `dateInXSDDateTime.sh`
2015/05/19/T/12/14/14
```

```
echo ${CSV2RDF4LOD_BASE_URI_OVERRIDE:-$CSV2RDF4LOD_BASE_URI}/id/quotation/`md5.sh -qs "$url"`/`dateInXSDDateTime.sh --uri-path \`dateInXSDDateTime.sh\``
http://ieeevis.tw.rpi.edu/id/quotation/68b329da9893e34099c7d8ad5cb9c940/2015/05/19/T/16/17/25
```

[pcurl.sh's quotation=](https://github.com/timrdf/csv2rdf4lod-automation/blob/master/bin/util/pcurl.sh#L194)

```
prov:qualifiedQuotation 
  <http://ieeevis.tw.rpi.edu/id/url/f07948b546481e3d51846539ceedc18d/quoted/2015/05/19/T/16/34/45>;
```