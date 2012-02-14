<center>csv2rdf4lod-automation is licensed under the [Apache License, Version 2.0](https://github.com/timrdf/csv2rdf4lod-automation/wiki/License)</center>

(apologies for the bad escaping - a bug in github?)

See [[conversion:Enhancement]].

_&amp;amp;amp;amp;quot;What does each row represent?&amp;amp;amp;amp;quot;_ is one of the first questions about an unfamiliar table of data. The `conversion:domain_name` enhancement answers this common question. For example, in our [quick and easy conversion](A quick and easy conversion), each row is an **oil well**; In the [White House visitor records](https://github.com/timrdf/csv2rdf4lod-automation/wiki/Example:-White-House-Visitor-Access-Records), each row is a person&amp;amp;#39;s visit to the White House.

Because many data curators commonly need to specify the `conversion:domain_name`, it is included in the default enhancement parameters.

```
      #conversion:enhance [
      #   conversion:domain_template &amp;amp;amp;amp;amp;amp;quot;thing_[r]&amp;amp;amp;amp;amp;amp;quot;;
      #   conversion:domain_name     &amp;amp;amp;amp;amp;amp;quot;Thing&amp;amp;amp;amp;amp;amp;quot;;
      #];
      #conversion:enhance [
      #   conversion:class_name &amp;amp;amp;amp;amp;amp;quot;Thing&amp;amp;amp;amp;amp;amp;quot;;
      #   conversion:subclass_of &amp;amp;amp;amp;amp;amp;lt;http://purl.org/...&amp;amp;amp;amp;amp;amp;gt;;
      #];
```

### Example - Oil Wells

If `conversion:domain_name` is not set, you&#39;ll end up with something like:

```
:thing_2
   raw:quadrant_no &quot;106&quot; ;
   raw:tvdss_driller &quot;0&quot; ;
   raw:well_registration_no &quot;106/20- 1&quot; ;
   raw:completion_date &quot;1990-11-01&quot; ;
```

but after setting the enhancement parameters to:

```
      conversion:enhance [
         conversion:domain_name     &quot;Oil Well&quot;;
      ];
```

you will get:

```
:oil_Well_2
   a local_vocab:Oil_Well ;
   e1:quadrant_no &quot;106&quot; ;
   e1:tvdss_driller &quot;0&quot; ;
   e1:well_registration_no &quot;106/20- 1&quot; ;
   e1:completion_date &quot;1990-11-01&quot; ;
.

local_vocab:Oil_Well 
   a rdfs:Class , owl:Class ;
   rdfs:label &quot;Oil Well&quot; .

:thing_2 con:preferredURI :oil_Well_2 .
```

### Effects

* Types the subject row (e.g. `local_vocab:Oil_Well`).
* changes the local name of the subject (e.g. `oil_Well_2` instead of `thing_2`). For more control of the local name or the full URI of the subject, see [[conversion:domain_template]].
* asserts a `con:preferredURI` from the `thing_2` row instance to (e.g.) `oil_Well_2`. This will lead anybody that was familiar with `:thing_2` to the preferred URI that includes a bit more human-friendly meaning.

### Datasets that use this enhancement

([results](http://logd.tw.rpi.edu/sparql?query-option=text&amp;amp;amp;amp;amp;amp;amp;amp;query=PREFIX+conversion%3A+%3Chttp%3A%2F%2Fpurl.org%2Ftwc%2Fvocab%2Fconversion%2F%3E%0D%0ASELECT+distinct+%3Fdataset+%3Ftemplate%0D%0AWHERE+{%0D%0A++GRAPH+%3Chttp%3A%2F%2Flogd.tw.rpi.edu%2Fvocab%2FDataset%3E++{%0D%0A++++%3Fdataset+conversion%3Aconversion_process+[%0D%0A+++++++conversion%3Aenhance+[%0D%0A++++++++++conversion%3Adomain_name+%3Ftemplate%0D%0A+++++++]%0D%0A++++]%0D%0A++}%0D%0A}&amp;amp;amp;amp;amp;amp;amp;amp;service-uri=&amp;amp;amp;amp;amp;amp;amp;amp;output=html&amp;amp;amp;amp;amp;amp;amp;amp;callback=&amp;amp;amp;amp;amp;amp;amp;amp;tqx=&amp;amp;amp;amp;amp;amp;amp;amp;tp=)):
```
PREFIX conversion: &amp;amp;amp;amp;amp;amp;amp;lt;http://purl.org/twc/vocab/conversion/&amp;amp;amp;amp;amp;amp;amp;gt;
SELECT distinct ?dataset ?template
WHERE {
  GRAPH &amp;amp;amp;amp;amp;amp;amp;lt;http://logd.tw.rpi.edu/vocab/Dataset&amp;amp;amp;amp;amp;amp;amp;gt;  {
    ?dataset conversion:conversion_process [
       conversion:enhance [
          conversion:domain_name ?template
       ]
    ]
  }
}
```
