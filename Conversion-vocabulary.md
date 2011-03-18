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


([results](http://logd.tw.rpi.edu/sparql?query-option=text&query=PREFIX+rdf%3A++++++++%3Chttp%3A%2F%2Fwww.w3.org%2F1999%2F02%2F22-rdf-syntax-ns%23%3E%0D%0APREFIX+rdfs%3A+++++++%3Chttp%3A%2F%2Fwww.w3.org%2F2000%2F01%2Frdf-schema%23%3E%0D%0APREFIX+conversion%3A+%3Chttp%3A%2F%2Fpurl.org%2Ftwc%2Fvocab%2Fconversion%2F%3E%0D%0ASELECT+distinct+%3Fs%0D%0AWHERE+{%0D%0A++GRAPH+%3Chttp%3A%2F%2Fpurl.org%2Ftwc%2Fvocab%2Fconversion%2F%3E+{%0D%0A++++{+%3Fs+a+rdf%3AProperty+}+union+{+%3Fs+a+rdfs%3AClass+}%0D%0A++}%0D%0A}&service-uri=&output=html&callback=&tqx=&tp=)):

```
PREFIX rdf:        <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
PREFIX rdfs:       <http://www.w3.org/2000/01/rdf-schema#>
PREFIX conversion: <http://purl.org/twc/vocab/conversion/>
SELECT distinct ?s
WHERE {
  GRAPH <http://purl.org/twc/vocab/conversion/> {
    { ?s a rdf:Property } union { ?s a rdfs:Class }
  }
}
```