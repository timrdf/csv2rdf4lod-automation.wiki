Different [[CSV2RDF4LOD environment variables]] apply in different situations:

* depending on the Project you are working on.
* depending on the Machine you are working on.
* depending on who You are (as opposed to your team members).
* depending on what you are doing (i.e., Session).

For example, you could be working on LOGD, LOBD, SWQP, or OrgPedia. All of which have a different `CSV2RDF4LOD_BASE_URI` (<http://logd.tw.rpi.edu>, <http://health.tw.rpi.edu>, etc.)

```
csv2rdf4lod-source-me-as-lebot.sh  
csv2rdf4lod-source-me-for-logd.sh  
csv2rdf4lod-source-me-on-gemini.sh  
csv2rdf4lod-source-me-on-sam.sh
```

See also [[Version control strategies: only the essential minimum is needed]]