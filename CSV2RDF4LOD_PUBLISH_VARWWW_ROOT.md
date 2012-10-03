### What is first

* [[CSV2RDF4LOD environment variables]]

### Let's get to it!

`CSV2RDF4LOD_PUBLISH_VARWWW_ROOT` is used to specify the path to the htdocs directory; linking files within this directory will make them available on the web for download. The VoID metadata that the converter includes with its output references data dump files that need to exist within `$CSV2RDF4LOD_PUBLISH_VARWWW_ROOT`. The automation places these files correctly if `CSV2RDF4LOD_PUBLISH_VARWWW_DUMP_FILES` is true.

### Getting the unix permissions correct

The htdocs directory is usually has restricted unix permissions, and using `root` should be avoided to write to that directory. This section describes how to set up a user for the project so that it can write to `CSV2RDF4LOD_PUBLISH_VARWWW_ROOT`.

```
adduser healthdata
```

Next, lock the account by editing `/etc/passwd` and `/etc/shadow` to have `*` in the password field. This ensures that the account cannot be accessed by `ssh` or `su`; the only way into the user is by using `sudo su - healthdata`.

```
chown -R healthdata /var/www
```