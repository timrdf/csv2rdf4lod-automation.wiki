### What is first

### What we will cover


### Let's get to it!

```
export CLASSPATH=$CLASSPATH`$CSV2RDF4LOD_HOME/bin/util/cr-situate-classpaths.sh`

java edu.rpi.tw.data.csv.impl.CSVHeaders 2012-Aug-21-v4/manual/nced_repo_datasets_v4.csv > v4

java edu.rpi.tw.data.csv.impl.CSVHeaders 2012-Sep-05-v5/manual/nced-metadata-2012-Sep-05-v5.csv > v5

bash-3.2$ diff -y -W 138 v4 v5
name									name
dirs								    <
start_end_date								start_end_date
contact_name								contact_name
abstract								abstract
start_pub_date								start_pub_date
end_pub_date								end_pub_date
all_keywords								all_keywords
all_authors								all_authors
location_names								location_names
angelo_reserve							    |	Project Dir
```


### What is next