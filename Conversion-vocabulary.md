See [[conversion:Enhancement]].

namespace: <http://purl.org/twc/vocab/conversion/>

Debugging query: Which predicates have been used but not defined? ([results](http://logd.tw.rpi.edu/sparql?query-option=text&query=PREFIX+conversion%3A+%3Chttp%3A%2F%2Fpurl.org%2Ftwc%2Fvocab%2Fconversion%2F%3E%0D%0APREFIX+ov%3A+%3Chttp%3A%2F%2Fopen.vocab.org%2Fterms%2F%3E%0D%0A%0D%0ASELECT+DISTINCT+%3Fpredicate%0D%0AWHERE+{%0D%0A%09GRAPH+%3Chttp%3A%2F%2Fpurl.org%2Ftwc%2Fvocab%2Fconversion%2FConversionProcess%3E+{%0D%0A%09%09[]+ov%3AcsvCol+[]+%3B+%3Fpredicate+[]+.%0D%0A%09%09FILTER+REGEX%28%3Fpredicate%2C+%22^http%3A%2F%2Fpurl.org%2Ftwc%2Fvocab%2Fconversion%2F%22%29%0D%0A%09}%0D%0A%09OPTIONAL+{%0D%0A%09%09GRAPH+%3Chttp%3A%2F%2Fpurl.org%2Ftwc%2Fvocab%2Fconversion%2F%3E+{%0D%0A%09%09%09%3Fpredicate+%3Fp+%3Fo%0D%0A%09%09}%0D%0A%09}%0D%0A%09FILTER%28!BOUND%28%3Fo%29%29%0D%0A}&service-uri=&output=html&callback=&tqx=&tp=)):

```
PREFIX conversion: <http://purl.org/twc/vocab/conversion/>
PREFIX ov: <http://open.vocab.org/terms/>

SELECT DISTINCT ?predicate
WHERE {
	GRAPH <http://purl.org/twc/vocab/conversion/ConversionProcess> {
		[] ov:csvCol [] ; ?predicate [] .
		FILTER REGEX(?predicate, "^http://purl.org/twc/vocab/conversion/")
	}
	OPTIONAL {
		GRAPH <http://purl.org/twc/vocab/conversion/> {
			?predicate ?p ?o
		}
	}
	FILTER(!BOUND(?o))
}
```