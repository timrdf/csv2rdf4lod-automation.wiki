<center>csv2rdf4lod-automation is licensed under the [Apache License, Version 2.0](https://github.com/timrdf/csv2rdf4lod-automation/wiki/License)</center>

Structural [[conversion:Enhancement]]s:

* [[conversion:charset]] - to specify the character encoding of the input file.
* [[conversion:HeaderRow]] - to specify the row that contains header data (or [dimensional values](Converting with cell based subjects)).
* [[conversion:DataStartRow]] - to specify the first (inclusive) row that contains data.
    * [[conversion:delimits_cell]] - to specify the character that terminates a cell.
    * [[conversion:Only_if_column]] - to omit processing a row if a certain column's value is missing.
    * [[conversion:Repeat_previous_if_empty_column]] - to "downfill" an empty cell with the value from above.
    * [[conversion:repeat_previous]] - to specify a value that indicates repetition (instead of just an [empty value](https://github.com/timrdf/csv2rdf4lod-automation/wiki/conversion:Repeat_previous_if_empty_column)).
    * __conversion:Omitted__ - to specify a column to omit.
* [[conversion:DataEndRow]] - to specify the last (inclusive) row that contains data.

----

* omit a column entirely (Dataset 1612 column 1)

```
      conversion:enhance [
         ov:csvCol        1;
         ov:csvHeader "Irrelevant Data";
         a conversion:Omitted;
         conversion:range rdfs:Literal;
      ];
```

### Datasets that use this enhancement

(Dataset 1612 column 1)

NITRD's IT budget.
