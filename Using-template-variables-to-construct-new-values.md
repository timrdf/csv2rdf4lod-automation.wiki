### What datasets use Templates?

Datasets in <http://logd.tw.rpi.edu/sparql> that use templates ([results](http://logd.tw.rpi.edu/sparql?query-option=text&query=prefix+conversion%3A+%3Chttp%3A%2F%2Fpurl.org%2Ftwc%2Fvocab%2Fconversion%2F%3E%0D%0Aprefix+ov%3A+++++++++%3Chttp%3A%2F%2Fopen.vocab.org%2Fterms%2F%3E%0D%0A++++%0D%0Aselect+%3Fp+%3Fo+count%28%3Fo%29+as+%3Fcount%0D%0Awhere+{%0D%0A++graph+%3Chttp%3A%2F%2Fpurl.org%2Ftwc%2Fvocab%2Fconversion%2FConversionProcess%3E++{%0D%0A++++%3Fs+ov%3AcsvCol+%3Fcol%3B+%3Fp+%3Fo+.%0D%0A++++filter+%28%3Fp+!%3D+%28conversion%3Alabel%29%29%0D%0A++++filter+%28%3Fp+!%3D+%28conversion%3Acomment%29%29%0D%0A++++filter+%28%3Fp+!%3D+%28conversion%3Adelimits_object%29%29%0D%0A++++filter+regex%28%3Fp%2C+%22^http%3A%2F%2Fpurl.org%2Ftwc%2Fvocab%2Fconversion%2F.*%22%29%0D%0A++++filter+regex%28%3Fo%2C+%22.*\\[.*\\]%22%29+%23+NOTE%3A+markdown+is+not+showing+this+string+correctly.%0D%0A++}%0D%0A}+group+by+%3Fp+%3Fo+order+by+%3Fp+%3Fo+desc%28%3Fcount%29+&service-uri=&output=html&callback=&tqx=&tp=)):

```
prefix conversion: <http://purl.org/twc/vocab/conversion/>
prefix ov:         <http://open.vocab.org/terms/>
    
select ?p ?o count(?o) as ?count
where {
  graph <http://purl.org/twc/vocab/conversion/ConversionProcess>  {
    ?s ov:csvCol ?col; ?p ?o .
    filter (?p != (conversion:label))           # templates to name predicate are not recognized.
    filter (?p != (conversion:comment))         # templates in predicate comments are not recognized.
    filter (?p != (conversion:delimits_object)) # delimits_object specifies a pattern, not template.
    filter regex(?p, "^http://purl.org/twc/vocab/conversion/.*")
    filter regex(?o, ".*\\[.*\\]") # NOTE: markdown is not showing this string correctly.
  }
} group by ?p ?o order by ?p ?o desc(?count) 
```

### conversion: predicates that accept templates

* [[conversion:domain_template]] (will become [[conversion:subject_template]])
* [[conversion:range_template]] (will become [[conversion:object_template]])

### See also

See also [[Patterns versus Templates]].

### Java implementation

The comments on `edu.rpi.tw.data.csv.impl.CSVRecordTemplateFiller` list the template variables and their behavior.

The following methods implement the template filling:

* `edu.rpi.tw.data.csv.impl.DefaultEnrichmentParameters#fillTemplate` fills the namespace-type variables `[/]` etc.
* `edu.rpi.tw.data.csv.impl.CSVRecordTemplateFiller#fillTemplate(String)` fills the row-contextual variables `[@p]`, `[#3]`, `[r]`, `[c]`, etc.


### Issues 

<http://code.google.com/p/data-gov-wiki/issues/detail?id=25>
