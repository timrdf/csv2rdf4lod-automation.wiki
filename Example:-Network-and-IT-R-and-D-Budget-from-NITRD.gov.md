<center>csv2rdf4lod-automation is licensed under the [Apache License, Version 2.0](https://github.com/timrdf/csv2rdf4lod-automation/wiki/License)</center>

See [[Examples]].

In January 2011, we spent a day showing NITRD how to promote some of their data to RDF using csv2rdf4lod so we could integrate it with other existing datasets. During their visit, we worked with some row-based data from NSF, but the other dataset that they were interested in is available at <http://nitrd.gov/open/>, which requires [[cell-based conversion]] because it represents 4-ary statistical data.

<img src="https://github.com/timrdf/csv2rdf4lod-automation/raw/master/doc/images/csv2rdf4lod-interpretations-row-vs-cell.png" alt="diagram comparing row and cell based interpretations" width="50%"/>

I'm pretty excited about this dataset because it cites fiscal years, which is a common subject in government data and a good use case to demonstrate how RDF enhanced by csv2rdf4lod can be explicitly linked after only a little thought and care. That little bit of thought and care adds up each time, making problems like "**What other data would this connect to**?" trivial to answer.

Poking into the <http://nitrd.gov/open/> dataset, we see the total R&D budgets for a variety of agencies over the past twenty years. Since I've been staring at data.gov for a while, I know that US AID reports foreign aid to a variety of countries for a variety of reasons (and released it as [1554](http://logd.tw.rpi.edu/source/data-gov/dataset/1554) on data.gov). *The connection?* **Fiscal Year**. I know that, but how would *you*? Or even worse, how would *your computer*? Well, we *could* just ask the computer and it would tell us -- if we used csv2rdf4lod with some care.

The first hiccup in grabbing <http://nitrd.gov/open/> was the manual work to obtain the data files. 20 combo-box pull downs and a save-as for the spreadsheet, a csv, and a pdf (that's 60; don't miss one!). Or you could dig up the `man` page for `wget` to crawl a depth of `2`. I ended up `grep`ing through a `tidy`'d version of the html source. Encoding a quick description of the files in that page using RDFa would have helped find and access the data files more quickly. Alvaro helped me mock up the RDFa and we'll be forwarding it along when we send them the results of the raw conversion, initial enhancement, and cell-based enhancement so they can host it at <http://nitrd.gov/open/>.

After [pcurl'ing](Script: pcurl.sh) the data files into the `source/` directory of my [[conversion cockpit]], exporting the xls to csv into `manual/` (capturing the provenance with [justify.sh](Script: justify.sh)), and creating my [[conversion trigger]], I'm ready to pull it to produce the initial raw conversion into `automatic/`. Since I'm a proponent of quality RDF, my `CSV2RDF4LOD_PUBLISH_DELAY_UNTIL_ENHANCED` is set to `true` to prevent anything getting packaged up into `publish/`. Once I perform an enhancement, the packaging will happen regardless of `CSV2RDF4LOD_PUBLISH_DELAY_UNTIL_ENHANCED`'s value.

Second hiccup: NITRD encoded two statistical dimensions into the same cell: `FY 2010 Estimate` for one row and `FY 2010 Request` in an accompanying row. This required a tweak within `manual/` for each csv using a few `sed` commands and a few more minutes to verify the changes. The extra tweaking was captured using [justify.sh](Script: justify.sh) again using the `field_parse` inference rule.

Need [[conversion:subject_discriminator]] to remain the default to differentiate the row names among all 20 table files. [Omitted](conversion:Omitted) columns 13-16 because they do not contain data, set column 2 to be a [[conversion:Only_if_column]] to skip the non-data in the row after the budget types (it contains their acronyms). Added [[conversion:multiplier]] of 1,000,000. Promoted Fiscal Year to a [typed resource](https://github.com/timrdf/csv2rdf4lod-automation/wiki/conversion:range_name), [templating](conversion:object_template) its URI to LOGD's instance-hub. [Typed the row](conversion:domain_name) to `AgencyBudgetDistribution`. Added [[codebook enhancements]] to eliminate footnote references within agency names (e.g., `NIH 2` -> `NIH`), and [included](conversion:includes) them in the parameters for all 20 tables. Promoted Agency [to a URI](https://github.com/timrdf/csv2rdf4lod-automation/wiki/conversion:range-rdfs:Resource) and [typed it](conversion:range_name) to `Agency`, [asserting owl:sameAs via lod-links](conversion:links_via) to DBPedia using a lod-link file derived from a [google spreadsheet](https://spreadsheets.google.com/ccc?hl=en&key=tejNArOGrsY_mV1VeZhYCYg&authkey=CJ-ymcgH&hl=en#gid=0). Citing [unit of measure](Enhancement pattern: adding units to measurements) as <http://dbpedia.org/resource/United_States_dollar>. Added [last data row](conversion:DataEndRow) for all 20 tables. Subproperty'ing fiscal_year and agency to LOGD's predicates.

In FY07, I cheated and manually edited the input csv to avoid: `[] e2:program_component_area <....Cyber_Security_Information_Assurance_1>`. The right way to handle it would be a codebook enhancement on that particular column, but I'm not sure if that is implemented for cell-based conversion (hence the cheat).

### Queries

    PREFIX rdf:       <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
    PREFIX ov:         <http://open.vocab.org/terms/>
    PREFIX conversion: <http://purl.org/twc/vocab/conversion/>
    PREFIX vocab: <http://logd.tw.rpi.edu/source/nitrd-gov/dataset/federal_research_and_development_budget_for_networking_and_information_technology/vocab/>
    PREFIX e2:    <http://logd.tw.rpi.edu/source/nitrd-gov/dataset/federal_research_and_development_budget_for_networking_and_information_technology/vocab/enhancement/2/>
    PREFIX muo:   <http://purl.oclc.org/NET/muo/muo#>
    PREFIX logd:  <http://logd.tw.rpi.edu/vocab/>
    
    SELECT distinct ?fy ?agency ?pac ?in ?value
    WHERE {
      GRAPH <http://logd.tw.rpi.edu/source/nitrd-gov/dataset/federal_research_and_development_budget_for_networking_and_information_technology/version/2011-Jan-27>  {
        ?b a vocab:AgencyBudget;
           logd:fiscal_year ?fy;
           logd:agency      ?agency;
           e2:program_component_area ?pac;
           rdf:value        ?value;
           muo:measuredIn   ?in 
      }
    }

[results](http://logd.tw.rpi.edu/sparql?query-option=text&query=+PREFIX+rdf%3A+++++++%3Chttp%3A%2F%2Fwww.w3.org%2F1999%2F02%2F22-rdf-syntax-ns%23%3E%0D%0APREFIX+ov%3A+++++++++%3Chttp%3A%2F%2Fopen.vocab.org%2Fterms%2F%3E%0D%0APREFIX+conversion%3A+%3Chttp%3A%2F%2Fpurl.org%2Ftwc%2Fvocab%2Fconversion%2F%3E%0D%0APREFIX+vocab%3A+%3Chttp%3A%2F%2Flogd.tw.rpi.edu%2Fsource%2Fnitrd-gov%2Fdataset%2Ffederal_research_and_development_budget_for_networking_and_information_technology%2Fvocab%2F%3E%0D%0APREFIX+e2%3A++++%3Chttp%3A%2F%2Flogd.tw.rpi.edu%2Fsource%2Fnitrd-gov%2Fdataset%2Ffederal_research_and_development_budget_for_networking_and_information_technology%2Fvocab%2Fenhancement%2F2%2F%3E%0D%0APREFIX+muo%3A+++%3Chttp%3A%2F%2Fpurl.oclc.org%2FNET%2Fmuo%2Fmuo%23%3E%0D%0APREFIX+logd%3A++%3Chttp%3A%2F%2Flogd.tw.rpi.edu%2Fvocab%2F%3E%0D%0A%0D%0ASELECT+distinct+%3Ffy+%3Fagency+%3Fpac+%3Fin+%3Fvalue%0D%0AWHERE+{%0D%0A++GRAPH+%3Chttp%3A%2F%2Flogd.tw.rpi.edu%2Fsource%2Fnitrd-gov%2Fdataset%2Ffederal_research_and_development_budget_for_networking_and_information_technology%2Fversion%2F2011-Jan-27%3E++{%0D%0A++++%3Fb+a+vocab%3AAgencyBudget%3B%0D%0A+++++++logd%3Afiscal_year+%3Ffy%3B%0D%0A+++++++logd%3Aagency++++++%3Fagency%3B%0D%0A+++++++e2%3Aprogram_component_area+%3Fpac%3B%0D%0A+++++++rdf%3Avalue++++++++%3Fvalue%3B%0D%0A+++++++muo%3AmeasuredIn+++%3Fin+%0D%0A++}%0D%0A}%0D%0A&service-uri=&output=html&callback=&tqx=&tp=)
