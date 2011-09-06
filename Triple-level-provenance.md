When RDF triples are produced from tabular data, the [[provenance]] for each can be captured to cite its source.

[Spring 2010 Advanced Semantic Technologies Project - triple-level provenance - Tech Report](https://docs.google.com/Doc?docid=0AbTeDpS4-nUDZGNkYzQydm5fMGdid2Y3NGNx&hl=en)

so if you enable triple level provenance, it spews out NodeSets that justify reifications that omit a subject or predicate.

it omits reifying the subject for each column, and omits reifying the predicate for each row.

so you get M Nodesets justifying predicateless reifications

and N Nodesets justifying subjectless reifications.

Jim McCusker wrote a custom DESCRIBE handler that stitches them together when you query DESCRIBE <mysubject> <myprediate>

### Related work

* <http://www.bigdata.com/bigdata/blog/>