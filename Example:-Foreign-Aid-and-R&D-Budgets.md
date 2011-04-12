```
prefix muo:        <http://purl.oclc.org/NET/muo/muo#>
prefix base_vocab: <http://logd.tw.rpi.edu/vocab/>
prefix rdf:        <http://www.w3.org/1999/02/22-rdf-syntax-ns#>

select ?provider ?quantity ?units ?recipient ?purpose
where {
  graph <http://logd.tw.rpi.edu/source/data-gov/dataset/1554/version/2011-Jan-12> {
    ?aid 
      a                    base_vocab:Transaction ;
      base_vocab:provider  ?provider ;
      rdf:value            ?quantity;
      muo:measuredIn       ?units;
      base_vocab:recipient ?recipient;
      base_vocab:purpose   ?purpose
  }
}
```