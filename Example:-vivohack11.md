<center>csv2rdf4lod-automation is licensed under the [Apache License, Version 2.0](https://github.com/timrdf/csv2rdf4lod-automation/wiki/License)</center>

### Background

From May 4th to 7th 2011, [a bunch](http://sourceforge.net/apps/mediawiki/vivo/index.php?title=2011_VIVO_Hackathon#Attendees) of biomedical/semweb folks met up for a [hackathon](http://www.vivoweb.org/blog/2011/05/2011-vivo-hackathon-report) at University of Florida, graciously hosted by the [VIVO project](http://vivoweb.org/) ([local notes](VIVO)). In addition to meeting a bunch of great people, I had the privilege and pleasure of working with [Chintan Tank](http://www.cs.indiana.edu/cgi-pub/cdtank/websiteBuild) and [Nick Benik](https://profiles.google.com/nbenik/about) to extend VIVO's current coauthorship visualizations in some pretty cool ways. Our [very raw notes](http://titanpad.com/HsdYySMQHL) from during the hackathon are on titanpad.

[UF's article](http://post.health.ufl.edu/2011/07/19/hackers-start-your-computers/)

### Overview

The first two steps started independently:

* **Step 1A**) Expose the data in the visualizations using DERI's [Data Cube Vocabulary](http://publishing-statistical-data.googlecode.com/svn/trunk/specs/src/main/html/cube.html)
* **Step 1B**) Generate a big [owl:sameAs](http://www.w3.org/2002/07/owl#) graph and host at <http://sameas.org/store/vivo/>

**Step 2**) Next, we got to show off the power of RDF and linked data

* Grab the "data cube" behind the visualization (a user right-click copies the link when interested in extending the visualization shown)
* Give to a [third-party app](http://xcite.hackerceo.org/) to
    * determine URIs "behind the tally" of a histogram, 
    * fetch owl:sameAs URIs from [sameas.org](http://sameas.org/store/vivo/), 
    * resolve the URIs using content negotiation to augment University of Florida's data with data from WUSTL, Harvard, and bio2rdf.org.
    * recompute the visualization using the augmented data set.

Thanks to Hugh Glaser and Ian Millard for helping set up <http://sameas.org/store/vivo/> quickly enough for us to demo at the end of the hackathon.

### Step 1A: Exposing Data Cubes

Chintan modified some of VIVO's web site code to encode the visualization's coauthorship calculations as Data Cube and added a link next to the visualization in the web page.

TODO: Chintan describe where these are available and provide some examples. He emailed [a zip](https://github.com/timrdf/csv2rdf4lod-automation/blob/master/doc/examples/source/vivo-iu-edu/citation-network/version/vivohack11/source/datacubes-vivohack11.zip?raw=true) just after the hackathon, which we sent to cygri.

### Step 1B: Making a big owl:sameAs graph

Tim used this use case as an example to extend an existing dataset in TWC's [Linked Open Biomedical Data](http://code.google.com/p/twc-lobd/). He ended up with about 300,000 sameAs triples among entities named with URIs from bio2rdf.org, Harvard Profiles, WUSTL's VIVO, UF's VIVO, and RPI's LOBD. The map and diagram below illustrate the connections resulting from converting three different datasets:

* Nick's [crawl](https://github.com/timrdf/csv2rdf4lod-automation/blob/master/doc/examples/source/hms-harvard-edu/profiles-publications/version/vivohack11/source/multi-site_pmid2uri.zip?raw=true) of [WUSTL VIVO](http://vivo.wustl.edu/), [Univ Florida's VIVO](http://vivo.ufl.edu/), and [Harvard Profiles](http://connects.catalyst.harvard.edu/Profiles/search).
    * Nick walked the links and requested RDF from each page.
* [NCBI](http://www.ncbi.nlm.nih.gov/)'s [gene2pubmed](ftp://ftp.ncbi.nlm.nih.gov/gene/DATA/gene2pubmed.gz) dataset
    * This dataset reports which genes are mentioned by which publications.
* [NBIC](http://www.nbic.nl/)'s [pmid2doi](http://bet1.nbiceng.net/temp/pmid2doi.sql.gz) dataset
    * This dataset lists the DOI and pubmedID of the same publication (for 87M publications!).


<a href="https://github.com/timrdf/csv2rdf4lod-automation/raw/master/doc/images/vivohack11.pdf"><img src="https://github.com/timrdf/csv2rdf4lod-automation/raw/master/doc/images/vivohack11.png"/></a>

Some results from Nick:

```
Article Counts
-------------------------
  2,200 Cornell
  8,468 U of Florida [crawled]
     93 U of Indiana 
 33,620 Washington U of Med [crawled]
    118 Ponce
      0 Cornell Medical
     97 Scripps
284,000 Harvard Medical [crawled] 

Of the 3 sites crawled, 1,446 Articles had PubMedIDs at more than 1 site.
Example:   
 [site1:pmid=12345] === [site2:pmid=12345]


Of those 1,446 Articles occurring at 2 sites or more, 74 Articles had Authorship
links connected to Article's record at least 2 of the sites.
Example:  
  [site1:authorInAuthorship]<-->[site1:pmid=12345] === [site2:pmid=12345]<-->[site2:authorInAuthorship
```

### Step 2: Augmenting data behind a visualization


### Relate work

* http://www.doi2bib.org/
* http://www.crosscite.org/cn/
