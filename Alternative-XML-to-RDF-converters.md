<center>csv2rdf4lod-automation is licensed under the [Apache License, Version 2.0](https://github.com/timrdf/csv2rdf4lod-automation/wiki/License)</center>

* "An XML to RDF Java library (open source / apache 2) that’s compatible with  Jena. It’s blazingly fast and highly configurable. Available on GitHub https://github.com/AcandoNorway/XmlToRdf and on Maven http://mvnrepository.com/artifact/no.acando/xmltordf" - jena list [announcement](http://jena.markmail.org/search/#query:+page:1+mid:ymk5axx4rjovdoca+state:results) and [design justifications](http://jena.markmail.org/search/#query:+page:1+mid:ae4gormc62g5tbrv+state:results)
* <http://www.w3.org/2004/02/03-rdal/> - RDAL annotates the RelaxNG schema for some XML to specify how its instances should be cast to RDF. You could use RDAL to create XSLT templates for GRDDL.
* [[Krextor]] - First time I looked at this page, I skipped passed it. After discussing it with Christoph, I've decided I really should check it out.
* Jena's [Gloze](http://web.me.com/stevebattle/Gloze/Download.html) [zip](http://sourceforge.net/projects/jena/files/Gloze/) [pdf](http://web.me.com/stevebattle/Gloze/Publications/Entries/2006/4/13_Gloze__XML_to_RDF_and_back_again_files/GlozeJUC.pdf) [jena sourceforge](http://sourceforge.net/projects/jena/files/Gloze/) ([2016 summary](http://jena.markmail.org/search/#query:+page:1+mid:bcxwri2yx3zvlur5+state:results))
* SparqPlug, [section 8.1.4.3](https://svn.kwarc.info/repos/swim/doc/phd/phd.pdf)
* Pentaho Data Integration suite (http://kettle.pentaho.com/) for converting from relational DBs to RDF. They also used it to translate from XML to RDF.
* https://github.com/srdc/ontmalizer

### XSL crib sheet

(see also [[SDV organization]])

```
<xsl:variable name="prefixes">
<xsl:text><![CDATA[
@prefix prov:    <http://www.w3.org/ns/prov#>.
@prefix dcterms: <http://purl.org/dc/terms/>.
@prefix rdfs:    <http://www.w3.org/2000/01/rdf-schema#>.
@prefix foaf:    <http://xmlns.com/foaf/0.1/>.
@prefix pext:    <http://www.ontotext.com/proton/protonext#> .
]]></xsl:text>
</xsl:variable>
```

* `document-uri(/)` gives the file path of the input XML document.
* `replace(reverse(tokenize(document-uri(/),'/'))[1],'.tidy','')` gives the local name of the input XML document.

See also [[Scraping HTML]]

### Gibberish

For example data in [nsf-gov/awards/version/wget](https://github.com/timrdf/rim/tree/master/data/source/nsf-gov/awards/version/wget)
Is there a way to combine [[conversion:TemplatedTopicsEnhancement]] with XML as input?

```
<xsl:template match="rootTag/Award">
         conversion:topic [
            conversion:name "[AwardID]"; ### THIS is an XPath.
            a foaf:Person;
            prov:alternateOf [ 
               a foaf:Person;
               conversion:name "[#4]";
            ];
         ];

         conversion:topic [
            conversion:name "[#2]";
            a bibo:Article;
            prov:alternateOf [
               a bibo:Article;
               conversion:name "[#3]";
            ];
         ];

         conversion:topic [
            conversion:name "http://lod.hackerceo.org/VIVO2DOI/bundle/increment([#1])";
            a prov:Bundle, void:Dataset, void:Linkset;
            prov:wasDerivedFrom [
               a prov:Entity, prv:File;
               conversion:name "[/]id/url/md5/md5([#1])";
               prv:retrievedBy [ 
                  conversion:name "[/]id/url/md5/md5([#1])/access";
                  a prov:Activity, prv:DataAccess;
                  prv:accessedResource [ conversion:name "[#1]" ];
               ];
            ];
            void:target [ conversion:name "domain([#1])", 
                                          "domain([#2])", 
                                          "domain([#3])", 
                                          "domain([#4])" ];
            void:linkPredicate prov:alternateOf;
            sio:has-member [ conversion:name "[#1]", "[#2]", "[#3]", "[#4]" ];
         ];
```