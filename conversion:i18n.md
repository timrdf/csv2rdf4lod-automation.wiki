Inspired [by request](https://github.com/timrdf/csv2rdf4lod-automation/issues/113).

### Example

<https://github.com/timrdf/csv2rdf4lod-automation/blob/master/doc/examples/source/lebot/i18n/version/2011-Apr-19/manual/demo-i18n.csv.e1.params.ttl>

```
[] conversion:includes <https://github.com/timrdf/csv2rdf4lod-automation/raw/master/doc/i18n/es.params.ttl>;
```

### Reducing copy/paste with conversion:includes

To avoid re-producing the mappings in each parameters file, they can be referenced using [[conversion:includes]]:

```
   conversion:includes <https://github.com/timrdf/csv2rdf4lod-automation/raw/master/doc/i18n/es.params.ttl>;
```

### Ontology 

domain: `conv:ConversionProcess`

range: a bucket of symbol/interps.