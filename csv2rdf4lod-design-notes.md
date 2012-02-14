<center>csv2rdf4lod-automation is licensed under the [Apache License, Version 2.0](https://github.com/timrdf/csv2rdf4lod-automation/wiki/License)</center>

When visiting a row:

```
for each subject (1 if row-based; 1 or more if cell-based)
  for each column 1..C
     for each value (1 if no object delimiter; 1 or more if object delimiter)
        if: cell based
        if: implicit bundle
        else if : explicit bundle
        else: handle value
```
