### For all columns

<a href="https://spreadsheets.google.com/ccc?key=0Al9lLCZTXJQ2dGxLd1dTNkdGNUxQWlY2OW1fazAyWkE&hl=en#gid=0"><img src="https://github.com/timrdf/csv2rdf4lod-automation/raw/master/doc/examples/source/lebot/repeat-previous-symbol/version/2011-Apr-12/doc/japan-example.png" alt="screenshot of google spreadsheet"/></a>

```
   conversion:conversion_process [
      a conversion:EnhancementConversionProcess;
      conversion:enhancement_identifier "1";

      conversion:interpret [          
         conversion:symbol        "|";
         conversion:interpretation conversion:repeat_previous; 
      ]; 
```

```
:thing_13 
   raw:country             "|" ;
   raw:purpose             "personal" ;
   raw:year                "2011" ;
   raw:start_month         "" ;
   raw:end_month           "" ;
   raw:see_also            "|" ;
   raw:country_dbpedia_uri "|" ;
   ov:csvRow "12"^^xsd:integer .
```

```
:thing_13
   e1:country value_of_country:japan ;
   e1:purpose             "personal" ;
   e1:year                "2011" ;
   e1:start_month         "" ;
   e1:end_month           "" ;
   e1:see_also            <http://en.wikipedia.org/wiki/Fiscal_year> ;
   e1:country_dbpedia_uri dbpedia:Japan ;
   ov:csvRow "13"^^xsd:integer .
```
### For a specific column

(not implemented; [go vote](https://github.com/timrdf/csv2rdf4lod-automation/issues/110))

```
   conversion:conversion_process [
      a conversion:EnhancementConversionProcess;
      conversion:enhancement_identifier "1";

      conversion:enhance [
         ov:csvCol          1;
         conversion:interpret [          
            conversion:symbol        "|";
            conversion:interpretation conversion:repeat_previous; 
         ]; 
```