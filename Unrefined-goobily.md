From http://logd.tw.rpi.edu/technology/csv2rdf4lod:

csv2rdf4lod is any tool that transforms CSV and other tabular data to Linked Data-friendly RDF according to the conversion parameters specified by URI design for RDF conversion of CSV-based data.

http://logd.tw.rpi.edu/tools

Currently, we have a Java tool that converts CSV to RDF according to these parameters. A set of shell scripts has also been created to support automation of its use and application to data.gov datasets. This includes automatically retrieving the source data.gov csv files. Although this page describes how to use the automation provided by the shell scripts, it includes a section for how to use csv2rdf4lod.jar by itself.

See Triplify challenge 2010 - lebo and williams for a description of our submission or <a href="http://logd.tw.rpi.edu/tutorial/getting_started_csv2rdf4lod_create_verbatim_rdf_conversions_tabular_data">http://logd.tw.rpi.edu/tutorial/getting_started_csv2rdf4lod_create_verbatim_rdf_conversions_tabular_data</a> for a tutorial for how to use it.

Correspondence regarding this tool may be directed to lebot at rpi edu. 

<a href="http://logd.tw.rpi.edu/technology/rdf_extension_google_refine">rdf_extension_google_refine</a> discusses using Google Refine with DERI's RDF Extension to produce lod-link files for csv2rdf4lod.

<a href="http://www.opendataday.org/wiki/Tools">http://www.opendataday.org/wiki/Tools</a> lists some other tools.

<a href="https://github.com/timrdf/csv2rdf4lod-automation">GitHub repository</a>

<a href="https://github.com/timrdf/csv2rdf4lod-automation/wiki"><img src="http://qrcode.kaywa.com/img.php?s=8&d=https%3A%2F%2Fgithub.com%2Ftimrdf%2Fcsv2rdf4lod-automation%2Fwiki" alt="qrcode linking to csv2rdf4lod's github"/></a>

http://data-gov.tw.rpi.edu/wiki/Triplify_challenge_2010_-_lebo_and_williams

http://logd.tw.rpi.edu/vocab/Dataset

^^^ void is loaded into this


http://purl.org/twc/vocab/conversion/MetaDataset

^^^^ 92 and others are loaded into this.

    cd source/epa-gov-mcmahon-ethan
    rsync -auvz ./ logd.tw.rpi.edu:/work/data-gov/v2010/csv2rdf4lod/data/source/epa-gov-mcmahon-ethan/
    try --delete