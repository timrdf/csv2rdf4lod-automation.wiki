From http://logd.tw.rpi.edu/technology/csv2rdf4lod:

csv2rdf4lod is any tool that transforms CSV and other tabular data to Linked Data-friendly RDF according to the conversion parameters specified by URI design for RDF conversion of CSV-based data.

http://logd.tw.rpi.edu/tools

Currently, we have a Java tool that converts CSV to RDF according to these parameters. A set of shell scripts has also been created to support automation of its use and application to data.gov datasets. This includes automatically retrieving the source data.gov csv files. Although this page describes how to use the automation provided by the shell scripts, it includes a section for how to use csv2rdf4lod.jar by itself.

See Triplify challenge 2010 - lebo and williams for a description of our submission or <a href="http://logd.tw.rpi.edu/tutorial/getting_started_csv2rdf4lod_create_verbatim_rdf_conversions_tabular_data">http://logd.tw.rpi.edu/tutorial/getting_started_csv2rdf4lod_create_verbatim_rdf_conversions_tabular_data</a> for a tutorial for how to use it.

Correspondence regarding this tool may be directed to lebot at rpi edu. 

<a href="http://logd.tw.rpi.edu/technology/rdf_extension_google_refine">rdf_extension_google_refine</a> discusses using Google Refine with DERI's RDF Extension to produce lod-link files for csv2rdf4lod.

<a href="http://www.opendataday.org/wiki/Tools">http://www.opendataday.org/wiki/Tools</a> lists some other tools.

<a href="https://github.com/timrdf/csv2rdf4lod-automation">GitHub repository</a>

http://data-gov.tw.rpi.edu/wiki/Triplify_challenge_2010_-_lebo_and_williams

http://logd.tw.rpi.edu/vocab/Dataset

^^^ void is loaded into this


http://purl.org/twc/vocab/conversion/MetaDataset

^^^^ 92 and others are loaded into this.

    cd source/epa-gov-mcmahon-ethan
    rsync -auvz ./ logd.tw.rpi.edu:/work/data-gov/v2010/csv2rdf4lod/data/source/epa-gov-mcmahon-ethan/ --exclude .DS_Store [-n]
    try --delete

http://data-gov.tw.rpi.edu/wiki/Provenance_of_datafile_conversions


[[status::draft]] by [[dc:creator::Tim Lebo]].

While [http://logd.tw.rpi.edu/How_to_use_csv2rdf4lod_to_convert_CSV_to_RDF converting CSV data to RDF], some provenance can be captured to allow traceability from semantic web data to its pre-semweb location. (http://data-gov.tw.rpi.edu/wiki/Provenance_of_datafile_conversions)

[[File:Third-party third-party third-party.png|1000px]]

== Types of captured provenance ==

header crawl
* do-craw.sh

pcurl.sh
* dump file "next to" downloaded file.
* captures header information and transitive redirects.
* direct download
* redirected download

punzip.sh
* dump file "next to" each extracted file.

justify.sh
* source/a.xls manual/a.xls.csv

conversion invocation provenance
* justifies several output files with the jar invocation and its CSV and enhancement param files
* jar md5 names jar, rdf:type csv2rdf4lod (a set of converters)
* instances as linked data
* part of dump file in data-set.void (shares this with VoID)

row/col fragment provenance
* provenance fragments loaded into triple store with data
* ?s ?p bundled into UI
* UI events recover ?s ?p, construct describe query
* custom jena describe handler
* full PML realized on-the-fly when describing ?s ?p
* custom PML rendering showing source government spreadsheet and row/col value came from (before multiplication)
* http://www.rpi.edu/~lebot/us-uk/Behind-the-Data-Earning-Trust-with-Provenance-12-aug-2010.pdf
* http://www.rpi.edu/~lebot/us-uk/us-uk.html



Thanks to Alvaro for helping with the .htaccess from rpi.edu/~lebot:

    RewriteEngine on
    RewriteRule csv2rdf4lod.tgz https://github.com/timrdf/csv2rdf4lod-automation/tarball/master [R=301,L]

### URI construction for datasets with multiple (tabular) components.

Why was the table (indentified by `conversion:subject_discriminator`) tucked between `dataset/` and `version/`? 

* The ordering of components that is used to construct the URI of the dataset follows a decompositional metaphor.
    * i.e., `source/`s are grouped by the the aggregator's `base_uri`; `datasets/`s are grouped by their `source/`s; dataset components/tables/files/discriminators/subdatasets are grouped by their `dataset/`s; `version/`s are grouped by their `dataset/`s (or subdatasets); and entities are grouped by (initially) the versioned datasets or (eventually) the abstract datasets.
* individual tables are also more of a part of the dataset than a part of the version.
* We assume that the tables (i.e., the individual csv files) will persist across multiple versions. 
* This design was guided by logical organization and NOT physical organization of the data.
