https://github.com/timrdf/csv2rdf4lod-automation/issues/331

```
tax_id,GeneID,GO_ID,Evidence,Qualifier,GO_term,PubMed,Category
9606,2,GO:0051056,TAS,-,regulation of small GTPase mediated signal transduction,-,Process
```

Jim's looking for TRiG like:

```
graph <http://purl.org/twc/lobd/source/ncbi-nlm-nih-gov/entrez_gene_go/2_in_GO:0051056#assertion> {
    <http://bio2rdf/geneid:2> sio:is_part_of <http://purl.org/obo/go/GO_0051056>.
    <http://purl.org/obo/go/GO_0051056> a <http://purl.org/obo/go/Process>.
}

graph <http://purl.org/twc/lobd/source/ncbi-nlm-nih-gov/entrez_gene_go/2_in_GO:0051056#supporting> {
    <http://purl.org/twc/lobd/source/ncbi-nlm-nih-gov/entrez_gene_go/2_in_GO:0051056> sio:has-evidence 
      [a <http://purl.org/go/evidence/TAS>].
}
```