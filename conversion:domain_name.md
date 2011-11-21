See [[conversion:Enhancement]].

_"What does each row represent?"_ is one of the first questions about an unfamiliar table of data. The `conversion:domain_name` enhancement answers this common question. For example, in our [quick and easy conversion](A quick and easy conversion), each row is an **oil well**, while in the [White House visitors records](https://github.com/timrdf/csv2rdf4lod-automation/wiki/Example:-White-House-Visitor-Access-Records), each row is a visit to the White House.

Because `conversion:domain_name` is so common, it is included in the default enhancement parameters.

```
      #conversion:enhance [
      #   conversion:domain_template &amp;quot;thing_[r]&amp;quot;;
      #   conversion:domain_name     &amp;quot;Thing&amp;quot;;
      #];
      #conversion:enhance [
      #   conversion:class_name &amp;quot;Thing&amp;quot;;
      #   conversion:subclass_of &amp;lt;http://purl.org/...&amp;gt;;
      #];
```

### Example

    conversion:domain_name &amp;amp;quot;AgencyBudgetDistribution&amp;amp;quot;;

### Effects

* Types the subject row.
* changes the local name of the subject row&amp;amp;#39;s URI (`from thing_2` to `agencyBudgetDistribution_2`). For more control of the local name or the full URI of the subject, see [[conversion:domain_template]].
* asserts a `con:preferredURI` from the `thing_2` row instance to (e.g.) `agencyBudgetDistribution_2`. This *was* `owl:sameAs`, but has been withdrawn in favor of `con:preferredURI`.

### Datasets that use this enhancement

([results](http://logd.tw.rpi.edu/sparql?query-option=text&amp;amp;amp;query=PREFIX+conversion%3A+%3Chttp%3A%2F%2Fpurl.org%2Ftwc%2Fvocab%2Fconversion%2F%3E%0D%0ASELECT+distinct+%3Fdataset+%3Ftemplate%0D%0AWHERE+{%0D%0A++GRAPH+%3Chttp%3A%2F%2Flogd.tw.rpi.edu%2Fvocab%2FDataset%3E++{%0D%0A++++%3Fdataset+conversion%3Aconversion_process+[%0D%0A+++++++conversion%3Aenhance+[%0D%0A++++++++++conversion%3Adomain_name+%3Ftemplate%0D%0A+++++++]%0D%0A++++]%0D%0A++}%0D%0A}&amp;amp;amp;service-uri=&amp;amp;amp;output=html&amp;amp;amp;callback=&amp;amp;amp;tqx=&amp;amp;amp;tp=)):
```
PREFIX conversion: &amp;amp;lt;http://purl.org/twc/vocab/conversion/&amp;amp;gt;
SELECT distinct ?dataset ?template
WHERE {
  GRAPH &amp;amp;lt;http://logd.tw.rpi.edu/vocab/Dataset&amp;amp;gt;  {
    ?dataset conversion:conversion_process [
       conversion:enhance [
          conversion:domain_name ?template
       ]
    ]
  }
}
```