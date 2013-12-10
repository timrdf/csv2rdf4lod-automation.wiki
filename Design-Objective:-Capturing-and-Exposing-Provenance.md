<center>csv2rdf4lod-automation is licensed under the [Apache License, Version 2.0](https://github.com/timrdf/csv2rdf4lod-automation/wiki/License)</center>

See [[Provenance]].

Introduction 
==

Collecting, <a href="http://logd.tw.rpi.edu/tutorial/getting_started_csv2rdf4lod_create_verbatim_rdf_conversions_tabular_data">converting</a>, <a href="http://logd.tw.rpi.edu/tutorial/using_csv2rdf4lod_enhance_structure_its_initial_verbatim_rdf_conversions">enhancing</a>, and republishing data raises important concerns about the integrity of the resulting data products and applications that use them. For TWC, this is especially true because we are a university that aggregates a variety of governmental data from both government and non-government sources -- each with their own degree of authority and trustworthiness. To address this, we strive to provide a transparent process that allows data consumers to inspect the lineage of the data products we produce. The ability to accurately cite original data source organizations is a direct benefit of this transparency, allowing improved credibility for derived data products and applications. It also gives credit where credit is due for those you have spent a lot of time and energy to create the original data. The following figure illustrates a variety of challenges when aggregating data in a geographically and organizationally distributed system.

<img src="http://inference-web.org/w/images/5/5f/Third-party_third-party_third-party.png" width="700px"/>


Provenance captured during conversion  
========================  
Our aggregation process captures provenance during the following activities:

* <font color="#FF0000">1</font> - Following URL redirects from a dataset listing page to the actual data file download
* <font color="#FF0000">2</font> - Retrieving the data file
* <font color="#FF0000">3</font> - Extracting files from a zip file
* <font color="#FF0000">4</font> - Manual modification of original data file (coarse level)
* <font color="#FF0000">5</font> - Associating the RDF dump file from csv2rdf4lod's invocation with its tabular data file and parameter inputs
* <font color="#FF0000">6</font> - Enhanced predicate creation lineage
* <font color="#FF0000">7</font> - Associating data triples to the tabular cell that caused them
* <font color="#FF0000">8</font> - Populating named graph in LOGD SPARQL endpoint

<img src="http://logd.tw.rpi.edu/images/diagram/csv2rdf4lod-provenance-overview.png" alt="diagram of provenance captured during csv2rdf4lod conversion" width="700px"/>

<font color="#FF0000">1</font> -  Following URL redirects from a dataset listing page to the actual data file download  
==  

<a href="http://logd.tw.rpi.edu/demo/datagov_survey_dataset_modification_dates">Data.gov survey: data source modification dates</a> describes an example of how URL redirects are followed from data.gov's details page (e.g. http://www.data.gov/details/1000) to the actual data URL available from the hosting government agency (e.g. <a href="http://www.epa.gov/enviro/html/frs_demo/geospatial_data/state_files/state_single_nm.zip">http://www.epa.gov/enviro/html/frs_demo/geospatial_data/state_files/state_single_nm.zip</a>). The figure used in the discussion is reproduced below. This trace provides justification for its connection to data.gov and shows how we came to find the data that we retrieved. On a more practical level, it also allows us to associate the dataset to data.gov in a general fashion. Since csv2rdf4lod is agnostic to the source of information, it does not hard-code a dataset as being "from data.gov" or any other source you may be interested in curating -- it simply accepts short identifiers for the source, dataset, and version so that it can construct URIs for the entities it creates. Although the source identifier is used to create a URI for the source that can be described in detail later, and csv2rdf4lod allows for direct annotation within enhancement parameters itself, it would require an unreasonable amount of time to manually complete for thousands of datasets. With provenance, the connection from a __downloaded file__ (and its resulting dataset) to __how we found out about the file__ in the first place provides that connection with minimal effort.  

The trace illustrated below is captured using the data.gov-specific script [bin/dg-create-dataset-dir.sh](https://github.com/timrdf/csv2rdf4lod-automation/blob/master/bin/dg-create-dataset-dir.sh), which is run from the directory __/source/data-gov/__ using csv2rdf4lod's [directory structure convention](Directory Conventions). The script combines [bin/util/pcurl.sh](https://github.com/timrdf/csv2rdf4lod-automation/blob/master/bin/util/pcurl.sh) and a custom data.gov details page scrapper that asserts the `irw:refersTo` relationship between the details page and the data file download link. This same approach can be applied to dataset listing pages from organizations other than data.gov to produce the same type of connections.  

<img src="http://data-gov.tw.rpi.edu/w/images/3/37/Data.gov-survey-pml.png" width="800px"/>

<font color="#FF0000">2</font> - Retrieving the data file  
==  
The provenance of data file downloads is captured by csv2rdf4lod's utility [bin/util/pcurl.sh](https://github.com/timrdf/csv2rdf4lod-automation/blob/master/bin/util/pcurl.sh), which wraps the unix <code>curl</code> command to provide the same functionality with one addition -- the creation of an additional metadata file for each download requested. The metadata file contains the provenance of the retrieved file including:

* Original URL request, its HTTP header, and its reported last-modified dateTime.
* Final URL redirect, its HTTP header, and its reported last-modified dateTime.
* The version and md5 of the <code>curl</code> used to retrieve the URL.
* The dateTime at which the final URL was retrieved.
* An association between the downloaded file and the final URL from which it was retrieved.
* The md5 of the downloaded file.  

The following commands illustrate how to use <code>pcurl.sh</code> to capture the retrieval of the white house visitor list. First, the __source/__ directory is created to hold an exact copy of the file we retrieved from the White House (see [[Conversion cockpit]]). Although the location of this directory follows csv2rdf4lod's "source - dataset - version" naming convention, <code>pcurl.sh</code> can be used anywhere to request any URL. Next, we go into the source directory and call <code>pcurl.sh</code> like we would call <code>curl</code>. After it completes, we see the retrieved file and its provenance in the same directory. <code>pcurl.sh</code> also accepts the <code>-I</code> parameter to only retrieve the HTTP header information.  


```
$ mkdir -p /source/whitehouse-gov/visitor-records/version/0910/source
$ cd /source/whitehouse-gov/visitor-records/version/0910/source
$ pcurl.sh http://www.whitehouse.gov/files/disclosures/visitors/WhiteHouse-WAVES-Released-0910.csv
$ ls
  > WhiteHouse-WAVES-Released-0910.csv
  > WhiteHouse-WAVES-Released-0910.csv.pml.ttl
```


The results of these commands can be found on LOGD at <a href="http://logd.tw.rpi.edu/source/whitehouse-gov/provenance_file/visitor-records/version/0910/source/WhiteHouse-WAVES-Released-0910.csv">WhiteHouse-WAVES-Released-0910.csv</a> and <a href="http://logd.tw.rpi.edu/source/whitehouse-gov/provenance_file/visitor-records/version/0910/source/WhiteHouse-WAVES-Released-0910.csv.pml.ttl">WhiteHouse-WAVES-Released-0910.csv.pml.ttl</a>. For a more detailed discussion on dataset naming, dataset versioning, and the file directory structure used by csv2rdf4lod, see [naming phase](https://github.com/timrdf/csv2rdf4lod-automation/wiki/Conversion-process-phase:-name) and [[Directory Conventions]].

<font color="#FF0000">3</font> -  Extracting files from a zip file  
==

The provenance of data files extracted from a zip archive is captured by csv2rdf4lod's utility <code>punzip.sh</code>, which wraps the unix <code>unzip</code> command in the same way that <code>pcurl.sh</code> wraps <code>curl</code> as described above -- it creates an metadata file for each file extracted. The metadata file contains the provenance of the extracted file, including:

* The zip archive last-modified dateTime.
* The version and md5 of the <code>punzip</code> used to extract the file.
* The dateTime at which the file was retrieved.
* An association between the extracted file and the zip archive.
* The md5 of the extracted file.  

The following commands illustrate how to use <code>punzip.sh</code> to capture the extraction of files from a zip archive of the data.gov's dataset 1000 (EPA Facility Registry System Facilities for the State of New Mexico). 

```
$ cd /source/data-gov/1000/version/2010-Aug-30/source
$ ls
  > state_single_nm.zip
  > state_single_nm.zip.pml.ttl
$ punzip.sh state_single_nm.zip
$ ls
  > state_single_nm.zip
  > state_single_nm.zip.pml.ttl
  > Facility_State_File_Documentation_0401_2010.pdf
  > Facility_State_File_Documentation_0401_2010.pdf.pml.ttl
  > STATE_SINGLE_NM.CSV 
  > STATE_SINGLE_NM.CSV.pml.ttl
```

The results of these commands can be found on LOGD at <a href="http://logd.tw.rpi.edu/source/data-gov/provenance_file/1000/version/2010-Aug-30/source/STATE_SINGLE_NM.CSV.pml.ttl">STATE_SINGLE_NM.CSV.pml.ttl</a> and <a href="http://logd.tw.rpi.edu/source/data-gov/provenance_file/1000/version/2010-Aug-30/source/Facility_State_File_Documentation_0401_2010.pdf.pml.ttl">Facility_State_File_Documentation_0401_2010.pdf.pml.ttl</a>.


<font color="#FF0000">4</font> - Manual modification of original data file (coarse level)  
==
It is a primary objective in our aggregation process to minimize the amount of manual modifications throughout the process. The [structure assistance parameters](https://github.com/timrdf/csv2rdf4lod-automation/wiki/conversion%3AHeaderRow) provided by <a href="https://github.com/timrdf/csv2rdf4lod-automation/wiki">csv2rdf4lod</a> allow us to describe which non-data regions of an original tabular file should be avoided and how certain common interpretations should be applied -- including adding or [renaming column headers](https://github.com/timrdf/csv2rdf4lod-automation/wiki/conversion%3Alabel). This declarative-based approach reduces the amount of manual labor, preserves the state of original data _as we received it_, and decreases the risk of human error.

Unfortunately, not all modifications are supported, and situations may require manual effort to continue curating a dataset. 

---- 

For example, because csv2rdf4lod requires [3-star data](http://lab.linkeddata.deri.ie/2010/star-scheme-by-example/) and not proprietary 2-star data, $[[CSV2RDF4LOD_HOME]][bin/util/xls2csv.sh](https://github.com/timrdf/csv2rdf4lod-automation/blob/master/bin/util/xls2csv.sh) can be used to convert Excel formats to CSV. The following commands will retrieve (with provenance) an Excel file, convert it to CSV, and record the provenance of the CSV file.

```
$ cd source/data-gov/4383/version/2011-Nov-29/source
$ pcurl.sh http://explore.data.gov/download/wfna-38ey/XLS -n STELPRDC5087258 -e xls
 (creates STELPRDC5087258.xls and STELPRDC5087258.xls.pml.ttl)
$ cd source/data-gov/4383/version/2011-Nov-29/
$ mkdir manual/
$ xls2csv.sh source/STELPRDC5087258.xls -od manual/
 (creates manual/STELPRDC5087258_tblFMDirectory2011.xls.csv)
$ justify.sh source/STELPRDC5087258.xls manual/STELPRDC5087258_tblFMDirectory2011.xls.csv xls2csv
 (creates manual/STELPRDC5087258_tblFMDirectory2011.xls.csv.pml.ttl)
```

---- 
As an older example, the (<a href="http://www.whitehouse.gov/blog/2010/09/24/over-700000-records">24 September, 2010</a>) White House Visitors list changed from a comma-separated file to a tab-separated. Before the [cell delimiter](https://github.com/timrdf/csv2rdf4lod-automation/wiki/conversion:delimits_cell) enhancement was available, we needed to manually change the delimiter. Because an extra step is involved, we need to account for this in the provenance of our conversion. 

The following four unix commands illustrate how this **would be** achieved (though, the [cell delimiter](https://github.com/timrdf/csv2rdf4lod-automation/wiki/conversion:delimits_cell) should be used now). First, the __manual/__ directory is created to contain any data files that required manual intervention before continuing to the conversion process. Next, the original data file that we obtained from the White House website is used to create a modified analog in the __manual__ directory. Next, we note the association between the original and modified analog using the justify.sh script, which produces the justifications in __manual/WhiteHouse-WAVES-Released-0910.csv.pml.ttl__.


```
$ mkdir manual
$ cat source/WhiteHouse-WAVES-Released-0910.csv | tr '\t' ',' > manual/WhiteHouse-WAVES-Released-0910.csv
$ justify.sh source/WhiteHouse-WAVES-Released-0910.csv manual/WhiteHouse-WAVES-Released-0910.csv tab2comma
$ less manual/WhiteHouse-WAVES-Released-0910.csv.pml.ttl
```

The results of these commands can be found on LOGD at <a href="http://logd.tw.rpi.edu/source/whitehouse-gov/provenance_file/visitor-records/version/0910/manual/WhiteHouse-WAVES-Released-0910.csv.pml.ttl">WhiteHouse-WAVES-Released-0910.csv.pml.ttl</a>


<font color="#FF0000">5</font> - Associating the RDF dump file from csv2rdf4lod's invocation with its tabular data file and parameter inputs
==

As described in [conversion cockpit](https://github.com/timrdf/csv2rdf4lod-automation/wiki/Conversion-cockpit), the RDF from the conversion is placed in the `automatic/` directory in a file named to correspond to the input file from either `source/` or `manual/`. For example, when converting `source/STATE_SINGLE_PW.CSV` using the conversion parameters `manual/STATE_SINGLE_PW.CSV.e1.params.ttl`, the output appears in `automatic/STATE_SINGLE_PW.CSV.e1.ttl` and `STATE_SINGLE_PW.CSV.e1.ttl.pml.ttl` after pulling the [[conversion trigger]]. The first file contains the RDF created from the tabular input, while the `.void.ttl` file contains metadata describing the conversion process. (The `.void.ttl` extension is used for historical purposes; it was chosen before other types of metadata and provenance were included) The metadata includes:

* RDF property definitions 
    * (e.g. `e1:frs_facility_detail_report_url a rdf:Property`)
* RDFS class definitions 
    * (e.g. `ds1008_vocab:EPA_Region a rdfs:Class , owl:Class .`)
* VoID dataset hierarchy 
    * (e.g. <http://logd.tw.rpi.edu/source/data-gov/dataset/1008> `void:subset` <<http://logd.tw.rpi.edu/source/data-gov/dataset/1008/version/2010-Aug-30>)
* Creation and modification dates 
    * (`dcterms:modified "2011-11-28T15:13:44.627-05:00"^^xsd:dateTime`)
* Preferred namespace prefixes 
    * (e.g. `[] vann:preferredNamespacePrefix "pmlp"; vann:preferredNamespaceUri "http://inference-web.org/2.0/pml-provenance.owl#"`)
* Provenance of the conversion process (inputs, outputs, DOAP of conversion utility, time of invocation)
* Copy of conversion parameters
* Count of number of triples in dataset

csv2rdf4lod, implicit part of dataset and kept as separate subset.


<img src="http://logd.tw.rpi.edu/images/diagram/csv2rdf4lod-provenance-invocation-pml.png" width="800px"/>

<font color="#FF0000">6</font> - Enhanced predicate creation lineage  
==
<a href="http://logd.tw.rpi.edu/sparql.php?query-option=text&query=prefix+rdfs%3A+++++++%3Chttp%3A%2F%2Fwww.w3.org%2F2000%2F01%2Frdf-schema%23%3E%0D%0Aprefix+conversion%3A+%3Chttp%3A%2F%2Fpurl.org%2Ftwc%2Fvocab%2Fconversion%2F%3E%0D%0A%0D%0Aselect+distinct+%3Fenhanced_predicate+%3Fraw_predicate%0D%0Awhere+{%0D%0A++graph+%3Chttp%3A%2F%2Flogd.tw.rpi.edu%2Fsource%2Fepa-gov%2Fdataset%2Fair-quality-system%2Fversion%2Fmashathon%3E+{%0D%0A++++%3Fdataset++++++++++++conversion%3Auses_predicate+%3Fenhanced_predicate+.%0D%0A++++%3Fenhanced_predicate+conversion%3Aenhances+++++++%3Fraw_predicate+.%0D%0A++}%0D%0A}%0D%0A&service-uri=&output=html&callback=&tqx=&tp=">mashathon example</a>

The `conversion:enhances raw:frs_facility_detail_report_url` in the following description of `e1:location_address` allows any system working with `e1:frs_facility_detail_report_url` to find out that newer layers are used to describe the same resources described in the original table. In this example, the enhancement 1 layer changes the range Literal to a Resource.

These descriptions are in the same `automatic/*.e1.void.ttl` metadata file as described in the last section.

```
e1:frs_facility_detail_report_url 
  a rdf:Property ;
  ov:csvRow "1"^^xsd:integer ;
  ov:csvCol "1"^^xsd:integer ;
  ov:csvHeader "FRS_FACILITY_DETAIL_REPORT_URL" ;
  conversion:enhancement_layer "1" ;
  dcterms:isReferencedBy <http://logd.tw.rpi.edu/source/data-gov/dataset/1008/version/2010-Aug-30/conversion/enhancement/1> ;
  rdfs:label "FRS_FACILITY_DETAIL_REPORT_URL" ;
  rdfs:range rdfs:Resource ;
  conversion:enhances raw:frs_facility_detail_report_url .
```


<font color="#FF0000">7</font> - Associating data triples to the tabular cell that caused them
==

This is a prototype feature that needs motivation and use cases to develop. The [CSV2RDF4LOD environment variable](CSV2RDF4LOD environment variables) `CSV2RDF4LOD_CONVERT_PROVENANCE_GRANULAR` enables it, but has not been exercised since the proof of concept <a href="http://logd.tw.rpi.edu/demo/transparent_funding_using_provenance_justify_mashup_values">
Transparent funding: Using provenance to justify mashup values</a>. The demonstration is also discussed [on inference-web.org](http://inference-web.org/wiki/Behind_the_Data:_Earning_Trust_with_Provenance).

<font color="#FF0000">8</font> - Populating named graph in LOGD SPARQL endpoint
==

See [[Named graphs that know where they came from]] for a description of how provenance is loaded into a named graph while that named graph is populated with a RDF file from the web.


Where to go from here
==

* [[Provenance]] for a listing of provenance-related pages and topics.

Historical: Some links to previous material:

* <http://inference-web.org/wiki/Capturing_provenance_while_promoting_CSV_to_the_semantic_web>
* <http://data-gov.tw.rpi.edu/wiki/Provenance_of_datafile_conversions>
* <http://logd.tw.rpi.edu/tutorial/look_how_csv2rdf4lod_incorporates_provenance_its_tabular_conversions>
* Provenance of file format guesses modeled [here](https://github.com/timrdf/prizms/wiki/PRONOM#provenance-of-file-format-assertions)