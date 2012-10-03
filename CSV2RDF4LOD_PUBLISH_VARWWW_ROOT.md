CSV2RDF4LOD_PUBLISH_VARWWW_ROOT is used to specify the path to the htdocs directory; linking files within this directory will make them available on the web for download. The VoID metadata that the converter includes with its output references data dump files that need to exist within `$CSV2RDF4LOD_PUBLISH_VARWWW_ROOT`. The automation places these files correctly if `CSV2RDF4LOD_PUBLISH_VARWWW_DUMP_FILES` is true.

### Getting the unix permissions correct

The htdocs directory is usually has restricted unix permissions, and using `root` should be avoided to write to that directory. This section describes how to set up a user for the project so that it can write to `CSV2RDF4LOD_PUBLISH_VARWWW_ROOT`.

```
adduser healthdata
chown -R healthdata /var/www
```

The only way into the user is to: 

```
sudo su - healthdata
```