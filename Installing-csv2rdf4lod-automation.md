I'm in the process of writing this from scratch again now that we are on github, but in the mean time, check out existing [[csv2rdf4lod Tutorials]].

### Get the code

You can use git to get the code, or you can just grab the [tarball](https://github.com/timrdf/csv2rdf4lod-automation/tarball/master) or [zip](https://github.com/timrdf/csv2rdf4lod-automation/zip/master). We recommend you use git, since it more cleanly handles updating (and un-updating). The tarball and zip do provide a crude self-update mechanism (update-csv2rdf4lod-bin.sh), but it is not as eloquent. If you're worried about not knowing git, don't worry; you only need to know two of its commands.

    bash-3.2$ cd ~/Desktop

    bash-3.2$ git clone git://github.com/timrdf/csv2rdf4lod-automation.git
    Cloning into csv2rdf4lod-automation...
    remote: Counting objects: 420, done.
    remote: Compressing objects: 100% (246/246), done.
    remote: Total 420 (delta 223), reused 300 (delta 159)
    Receiving objects: 100% (420/420), 4.57 MiB | 1.01 MiB/s, done.
    Resolving deltas: 100% (223/223), done.

### Dependencies

The following are already included:

* [lod-materialize](https://github.com/kasei/lod-materialize) (though you'll need to `make` to compile the fast C-based version)
* [saxonb9-1-0-8j](http://saxon.sourceforge.net/) (The last version before Michael Kay removed Java extension support)
* [Sesame 2.3.1](http://www.openrdf.org/index.jsp) (and slf4j 1.5.6)

lod-materialize has perl and C implementations; you want the C version:

    cd csv2rdf4lod-automation/bin/lod-materialize/c/
    make

You don't need to do anything to set up Saxon and Sesame; they should be added to your path by install.sh.

But these are not:

* Java 6 JVM
* curl
* tidy - http://tidy.sourceforge.net
* rapper - http://download.librdf.org/source/ (grab a tarball, read README to ./configure; make; make install)
* RDF::Trine, see [[How csv2rdf4lod uses RDF::Trine]]


