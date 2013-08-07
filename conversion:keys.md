### What is first

* The owl:keys enhancement is a qualification that restricts the behavior of [[conversion:links_via]].

### What we will cover


### Let's get to it

This [[conversion:Enhancement]] is loosely analogous to [owl:key](http://www.w3.org/TR/2012/REC-owl2-syntax-20121211/#Keys).

`bash-3.2$ cat manual/test.csv` contains: 

```
name,state,company
susy,CA,CA
paul,MA,MA
```

`bash-3.2$ cat manual/links-via.ttl ` contains:

```
@prefix dcterms: <http://purl.org/dc/terms/> .

<http://dbpedia.org/resource/M._A._Hanna_Company> 
   a <http://dbpedia.org/ontology/Company>;
   dcterms:identifier "MA" .

<http://logd.tw.rpi.edu/id/us/state/Massachusetts> 
   a <http://dbpedia.org/class/yago/StatesOfTheUnitedStates>.

<http://dbpedia.org/resource/Computer_Associates> 
   a <http://dbpedia.org/ontology/Company>;
   dcterms:identifier "CA" .

<http://logd.tw.rpi.edu/id/us/state/California> 
   a <http://dbpedia.org/class/yago/StatesOfTheUnitedStates>.
```

### What is next