### What is first

* [cr-cron.sh](https://github.com/timrdf/csv2rdf4lod-automation/blob/master/bin/cr-cron.sh) automates much of the construction of secondary derived datasets.
* [[Aggregating subsets of converted datasets]] is a less-informative sibling to producing secondary derivative datasets, since that just repackages existing data/metadata instead of deriving novel information from the existing data.
* The need and broad applicability of secondary derived datasets was annealed during [twc-healthdata](https://github.com/jimmccusker/twc-healthdata/wiki).

### What we will cover

* [Enabling](https://github.com/timrdf/csv2rdf4lod-automation/wiki/Secondary-Derivative-Datasets#enabling)
* [What's available](https://github.com/timrdf/csv2rdf4lod-automation/wiki/Secondary-Derivative-Datasets#available-derived-datasets)
* [Implementing a derived dataset](https://github.com/timrdf/csv2rdf4lod-automation/wiki/Secondary-Derivative-Datasets#implementing-a-derived-dataset)

### Let's get to it!

#### Design principles

Monotonicity / Idempotency.

#### Enabling

[pr-enable-dataset.sh](https://github.com/timrdf/prizms/blob/master/bin/dataset/pr-spobal-ng.sh) provides the ability to enable any of of the built-in secondary derived datasets that come with [Prizms](https://github.com/timrdf/prizms/wiki). Running it from within the conversion [data root](csv2rdf4lod automation data root) without any parameters shows the status for all available derived datasets.

```
lebot@hub:~/prizms/hub/data/source$ cr-pwd.sh 
source/

lebot@hub:~/prizms/hub/data/source$ pr-enable-dataset.sh 
Available datasets:
   pr-spobal-ng           is *not* enabled at hub/pr-spobal-ng/version/latest/retrieve.sh (/home/lebot/opt/prizms/bin/dataset/pr-spobal-ng.sh)
   cr-aggregate-eparams   is *not* enabled at hub/cr-aggregate-eparams/version/latest/retrieve.sh (/home/lebot/opt/prizms/repos/csv2rdf4lod-automation/bin/secondary/cr-aggregate-eparams.sh)
```

`pr-enable-dataset.sh` leverages csv2rdf4lod-automation's [[Triggers]] mechanism to derive secondary datasets using the same mechanisms that are used to process a single dataset. `pr-enable-dataset.sh ` enable a derived datasets by inserting a trigger within the appropriate "SDV" [[directory conventions]].


```
lebot@hub:~/prizms/hub/data/source$ pr-enable-dataset.sh --as-latest cr-aggregate-eparams
Created hub/cr-aggregate-eparams/version/latest/retrieve.sh -> /home/lebot/opt/prizms/repos/csv2rdf4lod-automation/bin/secondary/cr-aggregate-eparams.sh
```

Rerunning the overview shows that `cr-aggregate-eparams` is now enabled.

```
lebot@hub:~/prizms/hub/data/source$ pr-enable-dataset.sh 
Available datasets:
   pr-spobal-ng           is *not* enabled at hub/pr-spobal-ng/version/latest/retrieve.sh (/home/lebot/opt/prizms/bin/dataset/pr-spobal-ng.sh)
   cr-aggregate-eparams   is enabled at hub/cr-aggregate-eparams/version/latest/retrieve.sh (/home/lebot/opt/prizms/repos/csv2rdf4lod-automation/bin/secondary/cr-aggregate-eparams.sh)
```

Now commit the pointers, so that the production user can find them.

```
lebot@hub:~/prizms/hub/data/source/hub$ git add -f pr-neighborlod/src pr-neighborlod/version/retrieve.sh 
lebot@hub:~/prizms/hub/data/source/hub$ git commit -m 'enabled pr-neighborlod'
```

##### CSV2RDF4LOD_PUBLISH_OUR_SOURCE_ID 

Derived datasets are created with a source identifier for "us".

##### Avoiding redundant versions with the version "latest"

Provide the argument, situate the trigger in the `version/latest` instead of just in `version/`.

##### Transporting enabled datasets across Prizms nodes

If you mirror a Prizms node, the soft link that `pr-enable-dataset.sh` creates and becomes version controlled will likely break. Fortunately, Prizms will be able to recognize this inconsistency and use the naming convention to automatically fix the reference.

#### Aggregated portions of other datasets

Some of the automated datasets only aggregate useful subsets of existing datasets. See [[Aggregating subsets of converted datasets]] for a listing.

#### cr-isdefinedby

[cr-isdefinedby.sh](https://github.com/timrdf/csv2rdf4lod-automation/blob/master/bin/dataset/cr-isdefinedby.sh) gathers up all predicates and classes occurring in a Prizms node and asserts [rdfs:isDefinedBy](http://www.w3.org/TR/rdf-schema/#ch_isdefinedby) its namespace and [prov:wasAttributedTo](http://www.w3.org/TR/prov-o/#wasAttributedTo) its domain. This is used in the web site to organize terminology that occurs in the data. Find all asserted properties and classes, and assert rdfs:isDefinedBy to their namespace.

* This dataset is incremental, and thus should be enabled at the version level (not as a "latest").

#### cr-linksets

cr-linksets gathers up all URIs in a Prizms node that are outside of its namespaces to find those that fall within a LOD Cloud Diagram bubble. See [[Finding Linksets among Linked Data Bubbles]]

* This dataset recalculates each time. If it is 'latest', a history will not be kept for how this Prizms node became a more integrated part of the rest of the LOD Cloud. If it is "versioned", you will be able to observe this growth.

#### cr-sitemap

[cr-sitemap.sh](https://github.com/timrdf/csv2rdf4lod-automation/blob/master/bin/dataset/cr-sitemap.sh) produces a sitemap for robots.txt, so that automated agents can navigate the Prizms node data site. See Sindice at [[Ping the Semantic Web]].

#### pr-spobal-ng

Deriving SPO Balance

* [pr-spobal-ng](https://github.com/timrdf/prizms/wiki/pr-spobal-ng) calculates [SPO Balance](https://github.com/timrdf/vsr/wiki/SPO-Balance) for every named graph in a Prizms node's SPARQL endpoint.
* [pr-spobal-full-dump](https://github.com/timrdf/prizms/wiki/pr-spobal-full-dump) calculates [SPO Balance](https://github.com/timrdf/vsr/wiki/SPO-Balance) for the Prizms node's full RDF dump.

#### pr-neighborlod

[pr-neighborlod](https://github.com/timrdf/prizms/wiki/pr-neighborlod) gathers up all URIs in a Prizms node that are outside of its namespaces, associates it to the URI's domain, and accumulates its Linked Data dereferenced RDF.

A more elaborate analysis would record whether the external URI was dereferenceable as RDF:

```
:new prov:specOf :external; 
     dcterms:date "2013-09-13T12:28:31+00:00"^^xsd:date;
     a NotDereferencable .
```

#### Deriving Between The Edge (BTE) Descriptions

https://github.com/timrdf/vsr/wiki/Characterizing-a-list-of-RDF-node-URIs#bte-vocabulary

#### SPARQL CONSTRUCTs

e.g. WCL use case


#### pr-sparql-log

An RDF dataset derived from `grep 'GET /sparql' /var/log/apache2/access.log`. This isn't implemented yet, but inspired by [Mariano Rico's email to dbpedia](http://sourceforge.net/mailarchive/message.php?msg_id=31831303). Some privacy concerns here... 

Questions we could answer:
* What clients are accessing my endpoint? (e.g. LODSPeaKr version 20130612, http://sparqles.okfn.org/, sindice?)

I'm really not in the mood to dig into parsing apache logs.

* http://www.leancrew.com/all-this/2013/07/parsing-my-apache-logs/ provides some python

What is the access.log pattern? My directive is `CustomLog /var/log/apache2/access.log combined` which [follows log pattern](http://httpd.apache.org/docs/2.2/mod/mod_log_config.html#customlog) `"%h %l %u %t \"%r\" %>s %b \"%{Referer}i\" \"%{User-agent}i\""`

An example log message:

```
192.168.1.62 - - [10/Jan/2014:02:33:11 +0000] "GET /sparql?show_inline=0&named_graph=&output=rdf&query=PREFIX+dcterms%3A+%3Chttp%3A%2F%2Fpurl.org%2Fdc%2Fterms%2F%3E%0APREFIX+void%3A+%3Chttp%3A%2F%2Frdfs.org%2Fns%2Fvoid%23%3E%0APREFIX+dcterms%3A++++%3Chttp%3A%2F%2Fpurl.org%2Fdc%2Fterms%2F%3E%0APREFIX+void%3A+++++++%3Chttp%3A%2F%2Frdfs.org%2Fns%2Fvoid%23%3E%0APREFIX+conversion%3A+%3Chttp%3A%2F%2Fpurl.org%2Ftwc%2Fvocab%2Fconversion%2F%3E%0APREFIX+health%3A+++++%3Chttp%3A%2F%2Fpurl.org%2Ftwc%2Fhealth%2Fvocab%2F%3E%0A%0ACONSTRUCT+%7B%3Fdataset+%3Chttp%3A%2F%2Frdfs.org%2Fns%2Fvoid%23subset%3E+%3Fversioned+.%0A%3Fdataset+%3Chttp%3A%2F%2Fpurl.org%2Fdc%2Fterms%2Fidentifier%3E+%3Fid+.%0A%7D+WHERE%7B%0A+%3Fdataset+void%3Asubset+%3Fversioned+.%0A+%3Fversioned+void%3Asubset+%3Flayer+.%0A++%3Chttp%3A%2F%2Fopendap.tw.rpi.edu%2Fsource%2Fus%2Fdataset%2Fcr-linksets%2Fversion%2F2014-Jan-10%3E+void%3Asubset+%3FthisVersioned+.%0A++%3FthisVersioned+void%3Asubset+%3FthisLayer+.%0A++%7B%0A+++%3Flayer+health%3AsharesCellValuesWith+%3FthisLayer+.%0A++%7Dunion%7B%0A+++%3FthisLayer+health%3AsharesCellValuesWith+%3Flayer+.%0A++%7D%0A++optional+%7B+%3Fdataset+dcterms%3Aidentifier+%3Fid+%7D%0A%7D%0A HTTP/1.1" 200 468 "-" "LODSPeaKr version 20130612"
```


#### Available derived datasets

* those in [cr-cron.sh](https://github.com/timrdf/csv2rdf4lod-automation/blob/master/bin/cr-cron.sh#L276)
* vcard address -> lat/long
* raw analysis
* SPARQL constructs ala WCL property chain use case.
* https://github.com/timrdf/rdfstats/wiki
* alchemy of non-RDF linked data URIs, with dcterms:related for the pointers that alchemy provides.




#### Implementing a derived dataset

* [[Triggers]]
* Include the [tic](tic turtle in comments) `#3> <> a conversion:RetrievalTrigger`
* **IF** the trigger is smart enough to not repeat itself mindlessly if called repeatedly, use `#3> <> a conversion:RetrievalTrigger, conversion:Idempotent;`
* Arguments are `[-n] [version-identifier]`


### What is next