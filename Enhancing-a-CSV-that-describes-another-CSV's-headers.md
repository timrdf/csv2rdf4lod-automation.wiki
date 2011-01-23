Sometimes, a CSV is used to store metadata of another CSV's headers:

e.g., `manual/enviro-reports-and-indicators.csv` has the data:

    ID No.,Title,Organization,Year
    16,City of Bowie State of the Environment Report,Department of Planning and Economic Development,2009

and `manual/definitions-of-fields.csv`: 
 
    Column Heading,Definition
    ID No.,A unique reference number to facilitate the identification of resources.

The first column of the **data** CSV is named:

    http://logd.tw.rpi.edu/source/epa-gov-mcmahon-ethan/dataset/environmental-reports/vocab/enhancement/1/id_no

While the first row of the **metadata** CSV is referring to the header (and resulting predicate) of the **data** csv.

The objective is to name the subjects of the **metadata** CSV rows to match the predicates created during conversion of the **data** CSV, which can be done with the following enhancement (which uses [[Using template variables to construct new values|template variables]]:

    conversion:domain_template "[/sd]enhancement/[e]/[#1]";

