The directory that holds your data and organizes it according to the [[directory conventions]] that [csv2rdf4lod-automation](https://github.com/timrdf/csv2rdf4lod-automation/wiki) expects when it invokes any of its commands.

All data roots can be anywhere, as long as they end in `source/`

```
what-you-want/source/
```

Data roots contain structures following the [[directory conventions]], which follow the "source, dataset, version" pattern: 

```
what-you-want/source/SSS/DDD/version/VVV/source/their.csv
```

For example,

```
what-you-want/source/whitehouse-gov/visitor-records/version/1510/source/their.csv
```

See [[List of SPARQL endpoints containing datasets produced by csv2rdf4lod]] for a listing of **csv2rdf4lod automation data roots**.