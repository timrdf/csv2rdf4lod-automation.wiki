<center>csv2rdf4lod-automation is licensed under the [Apache License, Version 2.0](https://github.com/timrdf/csv2rdf4lod-automation/wiki/License)</center>

* <http://www.w3.org/2004/02/03-rdal/> - RDAL annotates the RelaxNG schema for some XML to specify how its instances should be cast to RDF. You could use RDAL to create XSLT templates for GRDDL.
* [[Krextor]] - First time I looked at this page, I skipped passed it. After discussing it with Christoph, I've decided I really should check it out.
* Jena's [Gloze](http://web.me.com/stevebattle/Gloze/Download.html) [zip](http://sourceforge.net/projects/jena/files/Gloze/) [pdf](http://web.me.com/stevebattle/Gloze/Publications/Entries/2006/4/13_Gloze__XML_to_RDF_and_back_again_files/GlozeJUC.pdf) [jena sourceforge](http://sourceforge.net/projects/jena/files/Gloze/)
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