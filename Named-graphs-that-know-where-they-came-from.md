-### Named graphs that know from where they came

42 	  	

-

43 	  	

-... and who put it there, and when they put it there.

44 	  	

-

45 	  	

-([results](http://logd.tw.rpi.edu/sparql?query-option=text&query=PREFIX+dcterms%3A++++%3Chttp%3A%2F%2Fpurl.org%2Fdc%2Fterms%2F%3E%0D%0APREFIX+sd%3A+++++++++%3Chttp%3A%2F%2Fwww.w3.org%2Fns%2Fsparql-service-description%23%3E%0D%0APREFIX+sioc%3A+++++++%3Chttp%3A%2F%2Frdfs.org%2Fsioc%2Fns%23%3E%0D%0APREFIX+pmlj%3A+++++++%3Chttp%3A%2F%2Finference-web.org%2F2.0%2Fpml-justification.owl%23%3E%0D%0APREFIX+hartigprov%3A+%3Chttp%3A%2F%2Fpurl.org%2Fnet%2Fprovenance%2Fns%23%3E%0D%0APREFIX+conversion%3A+%3Chttp%3A%2F%2Fpurl.org%2Ftwc%2Fvocab%2Fconversion%2F%3E%0D%0ASELECT+%3Fgraph+%3Fperson+%3Fwhen%0D%0AWHERE+{%0D%0A++GRAPH+%3Fgraph+{%0D%0A++++[]+pmlj%3AhasConclusion+[+sd%3Aname+%3Fgraph+]%3B%0D%0A+++++++pmlj%3AisConsequentOf+%3Finfstep+.%0D%0A++++OPTIONAL+{+%3Finfstep+hartigprov%3AinvolvedActor+%3Fuser+++}%0D%0A++++OPTIONAL+{+%3Finfstep+dcterms%3Adate+++++++++++++%3Fwhen+++}%0D%0A++++OPTIONAL+{+%3Fuser++++sioc%3Aaccount_of++++++++++%3Fperson+}%0D%0A++}%0D%0A}&service-uri=&output=html&callback=&tqx=&tp=)):

46 	  	

-

47 	  	

-```

48 	  	

-PREFIX dcterms: <http://purl.org/dc/terms/>

49 	  	

-PREFIX sd: <http://www.w3.org/ns/sparql-service-description#>

50 	  	

-PREFIX sioc: <http://rdfs.org/sioc/ns#>

51 	  	

-PREFIX pmlj: <http://inference-web.org/2.0/pml-justification.owl#>

52 	  	

-PREFIX hartigprov: <http://purl.org/net/provenance/ns#>

53 	  	

-PREFIX conversion: <http://purl.org/twc/vocab/conversion/>

54 	  	

-SELECT ?graph ?person ?when

55 	  	

-WHERE {

56 	  	

- GRAPH ?graph {

57 	  	

- [] pmlj:hasConclusion [ sd:name ?graph ];

58 	  	

- pmlj:isConsequentOf ?infstep .

59 	  	

- OPTIONAL { ?infstep hartigprov:involvedActor ?user }

60 	  	

- OPTIONAL { ?infstep dcterms:date ?when }

61 	  	

- OPTIONAL { ?user sioc:account_of ?person }


- }


-}


-```