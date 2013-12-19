<center>csv2rdf4lod-automation is licensed under the [Apache License, Version 2.0](https://github.com/timrdf/csv2rdf4lod-automation/wiki/License)</center>

See [[frbr:mccusker2012parallel]] to see how we combined FRBR and cryptographic digests to address some [[provenance]] challenges in data integration tools (we digest RDF Abstract Graphs differently than their Manifestations).

<img src="https://github.com/timrdf/csv2rdf4lod-automation/raw/master/doc/images/frbr-narration.png" width="80%"/>

### Background resources

* [Linked Science 2011 workshop paper](http://ceur-ws.org/Vol-783/paper4.pdf)
* <http://www.loc.gov/cds/downloads/FRBR.PDF> - the smallest and most concise introduction to FRBR.
* <http://www.ifla.org/en/publications/functional-requirements-for-bibliographic-records>
* <http://people.lis.illinois.edu/~renear/renearcv.html>
* <http://inference-web.org/wiki/File:FRBRforInferenceWeb2011.ppt> - From Allen!
* <http://tw.rpi.edu/web/inside/ideas/SPAREvaluation>
* <http://tw.rpi.edu/proj/portal.wiki/images/9/98/Frbr-core.rdf.manual.graffle.pdf>
* [[frbr:lebo2011swpm]]
* http://citeseer.ist.psu.edu/viewdoc/summary?doi=10.1.1.58.3198 (@gcarothers)
* http://manu.sporny.org/tmp/json-ld.org/spec/ED/rdf-graph-normalization/20111016/ (@gcarothers)
    * http://appft1.uspto.gov/netacgi/nph-Parser?Sect1=PTO1&Sect2=HITOFF&d=PG01&p=1&u=%2Fnetahtml%2FPTO%2Fsrchnum.html&r=1&f=G&l=50&s1=%2220040098670%22.PGNR.&OS=DN/20040098670&RS=DN/20040098670 which includes awk and wasn't granted (@gcarothers)
* This post references two papers about the "nature of files" <http://hardware.slashdot.org/story/11/11/01/1249224/rethinking-the-nature-of-files>
* Musings on Document Identifiers for Legislative Data Thomas Bruce, Legal Information Institute, Cornell Law School DRAFT OF 2011-10-26
*  Who to follow
    * @LibrarianLite
    * @paradoxstar

#### Related tools

* Given two sets of RDF facts, [rdfDiff](https://github.com/paulhoule/infovore/wiki/rdfDiff) will output the difference between them in the RDF Patch format.