See [[conversion:Enhancement]].

One of the first questions about a table of data is, "What does each row represent?" The `conversion:domain_name` enhancement answers this question. For example, in our [quick and easy conversion](A quick and easy conversion), each row is an **oil well**. In in the [White House visitors records](https://github.com/timrdf/csv2rdf4lod-automation/wiki/Example:-White-House-Visitor-Access-Records), each row is a visit to the White House.

Because `conversion:domain_name` is so common, it is included in the default enhancement parameters.

```
      #conversion:enhance [
      #   conversion:domain_template "thing_[r]";
      #   conversion:domain_name     "Thing";
      #];
      #conversion:enhance [
      #   conversion:class_name "Thing";
      #   conversion:subclass_of <http://purl.org/...>;
      #];
```

### Example

    conversion:domain_name &quot;AgencyBudgetDistribution&quot;;

### Effects

* Types the subject row.
* changes the local name of the subject row&#39;s URI (`from thing_2` to `agencyBudgetDistribution_2`). For more control of the local name or the full URI of the subject, see [[conversion:domain_template]].
* asserts a `con:preferredURI` from the `thing_2` row instance to (e.g.) `agencyBudgetDistribution_2`. This *was* `owl:sameAs`, but has been withdrawn in favor of `con:preferredURI`.

### Datasets that use this enhancement

([results](http://logd.tw.rpi.edu/sparql?query-option=text&amp;query=PREFIX+conversion%3A+%3Chttp%3A%2F%2Fpurl.org%2Ftwc%2Fvocab%2Fconversion%2F%3E%0D%0ASELECT+distinct+%3Fdataset+%3Ftemplate%0D%0AWHERE+{%0D%0A++GRAPH+%3Chttp%3A%2F%2Flogd.tw.rpi.edu%2Fvocab%2FDataset%3E++{%0D%0A++++%3Fdataset+conversion%3Aconversion_process+[%0D%0A+++++++conversion%3Aenhance+[%0D%0A++++++++++conversion%3Adomain_name+%3Ftemplate%0D%0A+++++++]%0D%0A++++]%0D%0A++}%0D%0A}&amp;service-uri=&amp;output=html&amp;callback=&amp;tqx=&amp;tp=)):
```
PREFIX conversion: &lt;http://purl.org/twc/vocab/conversion/&gt;
SELECT distinct ?dataset ?template
WHERE {
  GRAPH &lt;http://logd.tw.rpi.edu/vocab/Dataset&gt;  {
    ?dataset conversion:conversion_process [
       conversion:enhance [
          conversion:domain_name ?template
       ]
    ]
  }
}
```