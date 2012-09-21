### What is first

### What we will cover

### Let's get to it!

This is not an enhancement. It is metadata about the dataset.

#### Example

https://github.com/timrdf/csv2rdf4lod-automation/issues/300

Looking at dataset [hub-healthdata-gov/hospital-compare](https://github.com/jimmccusker/twc-healthdata/tree/master/data/source/hub-healthdata-gov/hospital-compare)

```
rapper -g -o ntriples publish/hub-healthdata-gov-hospital-compare-2012-Jul-17.e1.ttl | awk '{print $2}' | sort -u > manual/e1-predicates.csv
rapper -g -o ntriples publish/hub-healthdata-gov-hospital-compare-2012-Jul-17.void.ttl | awk '$2 == "<http://purl.org/twc/vocab/conversion/uses_predicate>"{print $3}' | sort -u > manual/uses-predicate.csv
diff -y -W 250 manual/uses-predicate.csv manual/e1-predicates.csv
```

### What is next