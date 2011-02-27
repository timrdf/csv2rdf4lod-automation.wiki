### What datasets use Templates?

query for datasets that use it and show them here (any literal in the conversion parameters named graph that contains a "[").


    # at http://logd.tw.rpi.edu/sparql
    
    prefix conversion: <http://purl.org/twc/vocab/conversion/>
    prefix ov:         <http://open.vocab.org/terms/>
    
    select ?o count(?o) as ?count
    where {
      graph <http://purl.org/twc/vocab/conversion/ConversionProcess>  {
       ?s ov:csvCol ?col; ?p ?o .
       filter regex(?p, "^http://purl.org/twc/vocab/conversion/.*")
       filter regex(?o, ".*\\[.*\\]") # NOTE: markdown is not showing this string correctly.
      }
    } group by ?o order by desc(?count)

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
