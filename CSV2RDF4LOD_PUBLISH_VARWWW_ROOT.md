### What is first

* [[CSV2RDF4LOD environment variables]]

### What we will cover

The htdocs directory has restricted unix permissions, and it is bad practice to use `root` to write to that directory. This page describes how to set up a user for the project so that it can write to `CSV2RDF4LOD_PUBLISH_VARWWW_ROOT`.

### Let's get to it!

`CSV2RDF4LOD_PUBLISH_VARWWW_ROOT` is used to specify the path to the htdocs directory -- linking files within this directory will make them available on the web for download. The VoID metadata (created by the converter) references data dump URLs that need to exist within `$CSV2RDF4LOD_PUBLISH_VARWWW_ROOT`. The automation correctly places these files if `CSV2RDF4LOD_PUBLISH_VARWWW_DUMP_FILES` is true. This page uses an example to set up the user to serve from http://healthdata.tw.rpi.edu, `healthdata`.

### Getting the unix permissions correct

First, create the user `healthdata`, adding it to the group `tw` and also the groups `healthdata` and `wheel` (`admin` could replace the use of `wheel`):

```
sudo su
/usr/sbin/useradd healthdata
/usr/sbin/usermod -gtw -Ghealthdata,wheel healthdata
```

Next, lock the account by editing `/etc/shadow` to have `*` in the password field. This ensures that the account cannot be accessed by `ssh` or `su`; the only way into the user is by using `sudo su - healthdata`:

```
/etc/shadow, healthdata:!:15616:0:99999:7::: -> TODO
```

Then, change the ownership of `CSV2RDF4LOD_PUBLISH_VARWWW_ROOT`:

```
chown -R healthdata /var/www
```