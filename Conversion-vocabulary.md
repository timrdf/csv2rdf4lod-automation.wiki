<center>csv2rdf4lod-automation is licensed under the [Apache License, Version 2.0](https://github.com/timrdf/csv2rdf4lod-automation/wiki/License)</center>

See [[conversion:Enhancement]].

namespace: <http://purl.org/twc/vocab/conversion/>

### Queries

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


Debugging query: Which classes have been used but are not defined ([results](http://logd.tw.rpi.edu/sparql?query-option=text&query=PREFIX+conversion%3A+%3Chttp%3A%2F%2Fpurl.org%2Ftwc%2Fvocab%2Fconversion%2F%3E%0D%0APREFIX+ov%3A+%3Chttp%3A%2F%2Fopen.vocab.org%2Fterms%2F%3E%0D%0A%0D%0ASELECT+DISTINCT+%3Fclass%0D%0AWHERE+{%0D%0A%09GRAPH+%3Chttp%3A%2F%2Fpurl.org%2Ftwc%2Fvocab%2Fconversion%2FConversionProcess%3E+{%0D%0A%09%09[]+a+%3Fclass%0D%0A%09%09FILTER+REGEX%28%3Fclass%2C+%22^http%3A%2F%2Fpurl.org%2Ftwc%2Fvocab%2Fconversion%2F%22%29%0D%0A%09}%0D%0A%09OPTIONAL+{%0D%0A%09%09GRAPH+%3Chttp%3A%2F%2Fpurl.org%2Ftwc%2Fvocab%2Fconversion%2F%3E+{%0D%0A%09%09%09%3Fclass+%3Fp+%3Fo%0D%0A%09%09}%0D%0A%09}%0D%0A%09FILTER%28!BOUND%28%3Fo%29%29%0D%0A}%0D%0A&service-uri=&output=html&callback=&tqx=&tp=)):

```
PREFIX conversion: <http://purl.org/twc/vocab/conversion/>
PREFIX ov: <http://open.vocab.org/terms/>

SELECT DISTINCT ?class
WHERE {
	GRAPH <http://purl.org/twc/vocab/conversion/ConversionProcess> {
		[] a ?class
		FILTER REGEX(?class, "^http://purl.org/twc/vocab/conversion/")
	}
	OPTIONAL {
		GRAPH <http://purl.org/twc/vocab/conversion/> {
			?class ?p []
		}
	}
	FILTER(!BOUND(?o))
}
```


Terms defined in the vocabulary ([results](http://logd.tw.rpi.edu/sparql?query-option=text&query=PREFIX+rdf%3A++++++++%3Chttp%3A%2F%2Fwww.w3.org%2F1999%2F02%2F22-rdf-syntax-ns%23%3E%0D%0APREFIX+rdfs%3A+++++++%3Chttp%3A%2F%2Fwww.w3.org%2F2000%2F01%2Frdf-schema%23%3E%0D%0APREFIX+conversion%3A+%3Chttp%3A%2F%2Fpurl.org%2Ftwc%2Fvocab%2Fconversion%2F%3E%0D%0ASELECT+distinct+%3Fs%0D%0AWHERE+{%0D%0A++GRAPH+%3Chttp%3A%2F%2Fpurl.org%2Ftwc%2Fvocab%2Fconversion%2F%3E+{%0D%0A++++{+%3Fs+a+rdf%3AProperty+}+union+{+%3Fs+a+rdfs%3AClass+}%0D%0A++}%0D%0A}&service-uri=&output=html&callback=&tqx=&tp=)):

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

Making sure that terms defined in the vocab are resolvable: [results](http://logd.tw.rpi.edu/service/link_validator?urls=http%3A%2F%2Flogd.tw.rpi.edu%2Fsparql%3Fquery-option%3Dtext%26query%3DPREFIX%2Brdf%253A%2B%2B%2B%2B%2B%2B%2B%2B%3Chttp%253A%252F%252Fwww.w3.org%252F1999%252F02%252F22-rdf-syntax-ns%2523%3E%250D%250APREFIX%2Brdfs%253A%2B%2B%2B%2B%2B%2B%2B%3Chttp%253A%252F%252Fwww.w3.org%252F2000%252F01%252Frdf-schema%2523%3E%250D%250APREFIX%2Bconversion%253A%2B%3Chttp%253A%252F%252Fpurl.org%252Ftwc%252Fvocab%252Fconversion%252F%3E%250D%250ASELECT%2Bdistinct%2B%253Fs%250D%250AWHERE%2B%7B%250D%250A%2B%2BGRAPH%2B%3Chttp%253A%252F%252Fpurl.org%252Ftwc%252Fvocab%252Fconversion%252F%3E%2B%7B%250D%250A%2B%2B%2B%2B%7B%2B%253Fs%2Ba%2Brdf%253AProperty%2B%7D%2Bunion%2B%7B%2B%253Fs%2Ba%2Brdfs%253AClass%2B%7D%250D%250A%2B%2B%7D%250D%250A%7D%26service-uri%3D%26output%3Dcsv%26callback%3D%26tqx%3D%26tp%3D&limit=-1&nodrupal=on)
