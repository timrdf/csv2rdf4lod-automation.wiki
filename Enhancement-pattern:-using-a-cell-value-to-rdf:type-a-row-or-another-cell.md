### Template within range_name

todo

### Typing a row

```
      conversion:enhance [
         ov:csvCol          3;
         ov:csvHeader       "Type";
         conversion:equivalent_property rdf:type;
         conversion:range   rdfs:Resource;
         conversion:range_template "[/sd]vocab/[.]";
         conversion:interpret [
            conversion:symbol        "a";
            conversion:interpretation "Apple";
         ];
         conversion:interpret [
            conversion:symbol        "B";
            conversion:interpretation "Banana";
         ];
      ];
```

input:

```
Name,Mood,Type
joe,happy,a
sally,sad,B
```

result:
    :thing_1 a :d


### Typing another cell

