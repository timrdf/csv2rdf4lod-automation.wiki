<center>csv2rdf4lod-automation is licensed under the [Apache License, Version 2.0](https://github.com/timrdf/csv2rdf4lod-automation/wiki/License)</center>

[[Example: vivohack11]]

The ontology no longer defines the terms that everybody uses; they use [a screenshot of a spreadsheet](https://wiki.duraspace.org/display/VIVO/VIVO+Ontology+Classes+and+Properties.v1.4.1) instead.

### Links

* ontology <http://sourceforge.net/projects/vivo/files/Ontology/>
* email listserv <https://lists.sourceforge.net/lists/listinfo/vivo-dev-all>
* <http://www.vivoweb.org/blog/2011/05/2011-vivo-hackathon-report>
* <http://www.nsf.gov/od/oci/taskforces/>
* Feb 2014: https://wiki.duraspace.org/display/VIVO/VIVO-ISF+Ontology
* Feb 2014: There is also a class 'journal article' that is a subClassOf 'academic article', which in turn is a subclass of 'article', which is a subclass of 'Document'.
* Feb 2014: There is no class named "Publication" in VIVO-ISF.  Maybe there was at one time, but I don't recall.  There is bibo:Document, whose immediate parent is now Information Content Entity (http://purl.obolibrary.org/obo/IAO_0000030), which comes from the Information Artifact Ontology.  (It used to be vivo:InformationResource, which is now obsolete.)


2014 CSHALLs poster
* https://hackpad.com/Nicks-VIVOPROV-poster-HOmt8Hl43S0
* https://hackpad.com/Nicks-VIVOPROV-poster-6hj885khfNC

### Installing VIVO

VIVO documentation is scattered, so the general pattern is to wonder around and end up just emailing the main developer.

http://www.vivoweb.org/support/user-guide/installation

MySQL: *v5.1 or higher* -[VIVO v1.6 install instructions (Oct 2013)](http://sourceforge.net/projects/vivo/files/Project%20Documentation/VIVO_Release_V1.6_Installation_Guide.pdf/download)