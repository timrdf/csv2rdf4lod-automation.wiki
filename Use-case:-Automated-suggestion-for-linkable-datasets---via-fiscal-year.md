<center>csv2rdf4lod-automation is licensed under the [Apache License, Version 2.0](https://github.com/timrdf/csv2rdf4lod-automation/wiki/License)</center>

__Use Case Name:__ _Automated suggestion for linkable datasets - via fiscal year_

__Point of Contact Name:__ [Timothy Lebo](http://tw.rpi.edu/instances/TimLebo)

### Use Case Name

Automated suggestion for linkable datasets - via fiscal year

### Goal

The principle actor explores a dataset listing, finds interest in a financial dataset, and receives a recommendation to incorporate two other datasets for subsequent analysis.

### Summary

The __principle actor__ explores a [dataset listing](http://logd.tw.rpi.edu/datasets) curated by [Tetherless World Constellation's](http://tw.rpi.edu/web/) (TWC) [Linking Open Government Data](http://logd.tw.rpi.edu/about) (LOGD) group. The listing shows datasets from a variety of sources and offers references to the original data sources as well as RDF-encoded conversions that were created by the LOGD group. One advantage of the RDF-encoded conversions is the addition of explicit connections that do not exist among the original disparate datasets. These explicit connections are the result of interpretations codified by human curation that parameterize a conversion tool.

Using this listing, the __principle actor__ finds interest in the [R&D budget data from NITRD](http://logd.tw.rpi.edu/source/nitrd-gov/dataset/federal_research_and_development_budget_for_networking_and_information_technology) and receives a recommendation to consider incorporating [UK foreign aid data](http://logd.tw.rpi.edu/source/dfid-gov-uk/dataset/statistics-on-international-development-2009) from DFID and [US foreign aid data](http://logd.tw.rpi.edu/source/data-gov/dataset/1554) from USAID for subsequent analysis.

### Actors

* __Originating data source providers__ - An organization or person responsible for the creation of data.
    * [National Coordination Office (NCO) for Networking and Information Technology Research and Development (NITRD)](http://www.nitrd.gov/about/about_nco.aspx)
    * [United States Agency International Development (USAID)](http://www.usaid.gov)
    * [United Kingdom's Department for International Development (DFID)](http://www.dfid.gov.uk/)
* __Originating data source publishers__ - An organization or person responsible for providing the original data to others. Is often the _Originating data source provider_ or an agent entrusted by the same.
    * NITRD offers their data from [their own site](http://nitrd.gov/open/)
    * USAID offers their data through [a different site](http://gbk.eads.usaidallnet.gov) still affiliated with USAID.
    * DFID offers their data from [their own site](http://www.dfid.gov.uk/About-DFID/Finance-and-performance/Aid-Statistics/Statistics-on-International-Development-2009/)
* __Data re-publishers__ - An organization or person providing the original data (or a modified version) to others.
    * The organization responsible for the [different site](http://gbk.eads.usaidallnet.gov) that provides USAID's data.
    * The TWC [Linking Open Government Data](http://logd.tw.rpi.edu/about) group hosts links to the original data and RDF conversions of all three datasets (NITRD, USAID, DFID).
* __Data finders__ - An organization or person responsible for informing a _Data re-publisher_ or _Data catalog provider_ of the existence of a particular dataset.
    * [Jim Hendler](http://tw.rpi.edu/web/person/JimHendler) informed LOGD of NITRD's dataset.
    * USAID informs their second-party host of their data.
    * [James Michaelis](http://tw.rpi.edu/web/person/JamesMichaelis) informed LOGD of the datasets from USAID and DFID.
* __Data transformers__ - An organization or person responsible for transforming the original published data into alternative formats (with relatively little increase in structural information).
    * [Tim Lebo](http://tw.rpi.edu/web/person/TimLebo) probably did most of this.
* __Data enhancers__ - An organization or person responsible for transforming the original published data into alternative formats that _significantly increases_ the structural information.
    * Tim Lebo wrote enhancement parameters for all three datasets (NITRD, USAID, DFID).
* __Data catalog providers__ - An organization or person providing others' discovery of the original published data.
    * [data.gov](http://www.data.gov) provides [a page](http://www.data.gov/raw/1554/) listing the USAID's data, referring to [USAID's site](http://gbk.eads.usaidallnet.gov) to obtain the actual data. James Michaelis used this to find the USAID data.
    * The __principle actor__ used the [LOGD](http://logd.tw.rpi.edu) site to find all three datasets (NITRD, USAID, DFID).

### Preconditions

The following states of the system must be met for the trigger (below) to initiate the use case.

* The datasets must have been available from the __Originating data source providers__ (NITRD, USAID, DFID).
* The __Data finders__ (Jim Hendler, USAID, James Michaelis) must have informed the __Data re-publishers__ (second-party USAID site hosts, LOGD group) and __Data catalog providers__  (data.gov, LOGD group) of the existence of the datasets.
* The __Data enhancers__ (Tim Lebo) must have specified the appropriate interpretation parameters to the [csv2rdf4lod converter](https://github.com/timrdf/csv2rdf4lod-automation/wiki).
* The __Data re-publishers__ (Tim Lebo as part of LOGD) must have published the results of the newly aggregated datasets.
* The appropriate search apparatuses are in place to lead the __principle actor__ to dereference the [URI of the NITRD dataset](http://logd.tw.rpi.edu/source/nitrd-gov/dataset/federal_research_and_development_budget_for_networking_and_information_technology).

These preconditions are illustrated in the Activity Diagram below.

### Triggers

* Trigger 1: __Principle actor__ requests the [URI of the NITRD dataset](http://logd.tw.rpi.edu/source/nitrd-gov/dataset/federal_research_and_development_budget_for_networking_and_information_technology).

* Trigger 2: __Principle actor__ requests the [URI of the notion of Fiscal Year](http://logd.tw.rpi.edu/instance-hub/financial/fiscal-year/united-states/FY_1994).

* Trigger 3: __Principle actor__ requests the [URI of the property of fiscal_year](http://logd.tw.rpi.edu/vocab/fiscal_year).

### Basic Flow

* __Principle actor__ requests the [URI of the NITRD dataset](http://logd.tw.rpi.edu/source/nitrd-gov/dataset/federal_research_and_development_budget_for_networking_and_information_technology) and is redirected to a page describing it.
* __Principle actor__'s web browser requests the redirected page.
* The LOGD web server constructs and invokes a SPARQL query to the [LOGD SPARQL endpoint](http://logd.tw.rpi.edu/sparql).
* __Principle actor__'s web browser displays the resulting page with a section suggesting USAID and DFID's datasets, citing them by their URIs.
* __Principle actor__ requests the [URI of the USAID dataset](http://logd.tw.rpi.edu/source/data-gov/dataset/1554) and is redirected to a page describing it.
* __Principle actor__ requests the [URI of the NITRD dataset](http://logd.tw.rpi.edu/source/nitrd-gov/dataset/federal_research_and_development_budget_for_networking_and_information_technology) by pressing the web browser's back button.
* __Principle actor__ requests the [URI of the DFID dataset](http://logd.tw.rpi.edu/source/dfid-gov-uk/dataset/statistics-on-international-development-2009) and is redirected to a page describing it.

### Alternative Flow

* URIs for [NITRD dataset](http://logd.tw.rpi.edu/source/nitrd-gov/dataset/federal_research_and_development_budget_for_networking_and_information_technology), [USAID dataset](http://logd.tw.rpi.edu/source/data-gov/dataset/1554),  [DFID dataset](http://logd.tw.rpi.edu/source/dfid-gov-uk/dataset/statistics-on-international-development-2009), [the notion of Fiscal Year](http://logd.tw.rpi.edu/instance-hub/financial/fiscal-year/united-states/FY_1994), or [the property of fiscal_year](http://logd.tw.rpi.edu/vocab/fiscal_year) are not resolvable. This ends in an error state.

* __Principle actor__, instead of requesting the [URI of the NITRD dataset](http://logd.tw.rpi.edu/source/nitrd-gov/dataset/federal_research_and_development_budget_for_networking_and_information_technology), requests [the notion of Fiscal Year](http://logd.tw.rpi.edu/instance-hub/financial/fiscal-year/united-states/FY_1994) or [the property of fiscal_year](http://logd.tw.rpi.edu/vocab/fiscal_year). In each of these alternatives, a page is presented describing that entity (or relationship) and provides suggestions for related datasets based on common reference to the entity (or relationship).

### Post Conditions

* __Principle actor__ is aware of the related datasets and can decide if they are worth incorporating during subsequent analysis.
* __Principle actor__ has a conceptual understanding of how the related datasets are connected.

### Activity Diagram 

The following diagram shows how different agents were informed about a particular dataset, how knowledge of their existence led to an initial transformation and one (or more) enhancements, and how the system has the information required to suggest related datasets to the __principle actor__. We do not know who informed [usaidallnet.gov](http://gbk.eads.usaidallnet.gov) of USAID's data, and we do not know who informed [data.gov](http://data.gov) about the data hosted there. We __do__ know that James found out about USAID's data via [data.gov](http://data.gov) and informed the LOGD group. He also informed LOGD of the DFID data (which he presumably found via Google, which is not denoted). Jim Hendler informed LOGD about the NITRD data. Li Ding, Gino Gervasio, and Tim Lebo transformed the corresponding datasets to RDF using verbatim interpretations. Tim Lebo enhanced USAID and NITRD's data, while helping Gino enhance the DFID data. All resulting data was re-published by the LOGD infrastructure, available as dump files, linked data, and SPARQL endpoint. The LOGD Drupal site is populated by queries to the SPARQL endpoint.

<img src="http://inference-web.org/w/images/6/61/Nitrd-usaid-dfid-suggest-via-fiscal-year.png" alt="diagram showing flow from original data providers to principle actor" width="800px"/>

### Notes

    Data re-publisher subclassOf Data catalog provider .
    Data enhancer subClassOf Data transformer .

### Resources

This section lists the set of resources (data, services, systems that offer them) required to support the capabilities described in this use case.

<img src="http://inference-web.org/w/images/4/48/Nitrd-usaid-dfid-suggest-via-fiscal-year-2.png" alt="diagram showing flow from original data providers to principle actor" width="800px"/>

### Follow-up queries

```
prefix base_vocab: <http://logd.tw.rpi.edu/vocab/>
prefix muo:        <http://purl.oclc.org/NET/muo/muo#>
prefix dcterms:    <http://purl.org/dc/terms/>
prefix owl:        <http://www.w3.org/2002/07/owl#>
prefix rdf:        <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
select ?provider ?value ?units ?purpose
where {
  graph <http://logd.tw.rpi.edu/source/data-gov/dataset/1554/version/2011-Jan-12> {
    ?foreignAid 
       a base_vocab:Transaction ;
       muo:measuredIn       ?units ;
       base_vocab:provider  ?provider;
       base_vocab:recipient [ owl:sameAs <http://dbpedia.org/resource/Afghanistan> ] ;
       base_vocab:purpose   ?purpose ;
       dcterms:temporal <http://logd.tw.rpi.edu/instance-hub/financial/fiscal-year/united-states/FY_2002> ;
       rdf:value ?value
  }
}
```

```
prefix base_vocab: <http://logd.tw.rpi.edu/vocab/>
prefix muo:        <http://purl.oclc.org/NET/muo/muo#>
prefix dcterms:    <http://purl.org/dc/terms/>
prefix owl:        <http://www.w3.org/2002/07/owl#>
prefix rdf:        <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
select *
where {
  graph <http://logd.tw.rpi.edu/source/dfid-gov-uk/dataset/statistics-on-international-development-2009/version/2009-Nov-10> {
    ?foreignAid 
       a base_vocab:Transaction ;
       muo:measuredIn       ?units;
       base_vocab:provider  ?provider;
       base_vocab:recipient [ owl:sameAs ?recipient ] ;
       base_vocab:purpose   ?purpose;
       dcterms:temporal     ?fy ;
       rdf:value            ?value
  }
}
```

What recipients got money from both US and UK [results](http://logd.tw.rpi.edu/sparql?query-option=text&query=prefix+base_vocab%3A+%3Chttp%3A%2F%2Flogd.tw.rpi.edu%2Fvocab%2F%3E%0D%0Aprefix+muo%3A++++++++%3Chttp%3A%2F%2Fpurl.oclc.org%2FNET%2Fmuo%2Fmuo%23%3E%0D%0Aprefix+dcterms%3A++++%3Chttp%3A%2F%2Fpurl.org%2Fdc%2Fterms%2F%3E%0D%0Aprefix+owl%3A++++++++%3Chttp%3A%2F%2Fwww.w3.org%2F2002%2F07%2Fowl%23%3E%0D%0Aprefix+rdf%3A++++++++%3Chttp%3A%2F%2Fwww.w3.org%2F1999%2F02%2F22-rdf-syntax-ns%23%3E%0D%0Aselect+distinct+%3Frecipient%0D%0Awhere+{%0D%0A++graph+%3Chttp%3A%2F%2Flogd.tw.rpi.edu%2Fsource%2Fdfid-gov-uk%2Fdataset%2Fstatistics-on-international-development-2009%2Fversion%2F2009-Nov-10%3E+{%0D%0A++++%3FforeignAid+%0D%0A+++++++a+base_vocab%3ATransaction+%3B%0D%0A+++++++muo%3AmeasuredIn+++++++%3Funits%3B%0D%0A+++++++base_vocab%3Aprovider++%3Fprovider%3B%0D%0A+++++++base_vocab%3Arecipient+[+owl%3AsameAs+%3Frecipient+]+%3B%0D%0A+++++++base_vocab%3Apurpose+++%3Fpurpose%3B%0D%0A+++++++dcterms%3Atemporal+++++%3Ffy+%3B%0D%0A+++++++rdf%3Avalue++++++++++++%3Fvalue%0D%0A++}%0D%0A++graph+%3Chttp%3A%2F%2Flogd.tw.rpi.edu%2Fsource%2Fdata-gov%2Fdataset%2F1554%2Fversion%2F2011-Jan-12%3E+{%0D%0A++++%3FforeignAid2%0D%0A+++++++a+base_vocab%3ATransaction+%3B%0D%0A+++++++%23muo%3AmeasuredIn+++++++%3Funits+%3B%0D%0A+++++++%23base_vocab%3Aprovider++%3Fprovider%3B%0D%0A+++++++base_vocab%3Arecipient+[+owl%3AsameAs+%3Frecipient+]+%0D%0A+++++++%23base_vocab%3Apurpose+++%3Fpurpose+%3B%0D%0A+++++++%23dcterms%3Atemporal+%3Chttp%3A%2F%2Flogd.tw.rpi.edu%2Finstance-hub%2Ffinancial%2Ffiscal-year%2Funited-states%2FFY_2002%3E+%3B%0D%0A+++++++%23rdf%3Avalue+%3Fvalue%0D%0A++}%0D%0A}%0D%0A&service-uri=&output=html&callback=&tqx=&tp=)?

```
prefix base_vocab: <http://logd.tw.rpi.edu/vocab/>
prefix muo:        <http://purl.oclc.org/NET/muo/muo#>
prefix dcterms:    <http://purl.org/dc/terms/>
prefix owl:        <http://www.w3.org/2002/07/owl#>
prefix rdf:        <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
select distinct ?recipient
where {
  graph <http://logd.tw.rpi.edu/source/dfid-gov-uk/dataset/statistics-on-international-development-2009/version/2009-Nov-10> {
    ?foreignAid 
       a base_vocab:Transaction ;
       muo:measuredIn       ?units;
       base_vocab:provider  ?provider;
       base_vocab:recipient [ owl:sameAs ?recipient ] ;
       base_vocab:purpose   ?purpose;
       dcterms:temporal     ?fy ;
       rdf:value            ?value
  }
  graph <http://logd.tw.rpi.edu/source/data-gov/dataset/1554/version/2011-Jan-12> {
    ?foreignAid2
       a base_vocab:Transaction ;
       #muo:measuredIn       ?units ;
       #base_vocab:provider  ?provider;
       base_vocab:recipient [ owl:sameAs ?recipient ] 
       #base_vocab:purpose   ?purpose ;
       #dcterms:temporal <http://logd.tw.rpi.edu/instance-hub/financial/fiscal-year/united-states/FY_2002> ;
       #rdf:value ?value
  }
}
```
