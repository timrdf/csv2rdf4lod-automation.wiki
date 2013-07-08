### What is first

* conversion:fromCol is a type of [[conversion:Enhancement]]

### Let's get to it

```
      conversion:enhance [
         conversion:fromCol        2;
         conversion:toCol          4;
         a qb:Observation;
      ];
```

is equivalent to:

```
      conversion:enhance [
         ov:csvCol 2, 3, 4;
         a qb:Observation;
      ];
```

### What is next

* Created in response to [#339](https://github.com/timrdf/csv2rdf4lod-automation/issues/339)