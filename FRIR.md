Functional Requirements for Information Resources is an extension of [[FRBR]] to apply to digital [data files].

Its namespace is defined at http://prefix.cc/frir

<img src="https://github.com/timrdf/csv2rdf4lod-automation/raw/master/doc/images/frbr-narration.png" width="80%"/>

Diagram of the [[FRBR]] ontology: [pdf](https://tw.rpi.edu//proj/portal.wiki/images/9/98/Frbr-core.rdf.manual.graffle.pdf)

The gist of FRIR is that every file is its own distinct frbr:Item, and above it is its own "stack" of frbr:Manifestation, frbr:Expression, and frbr:Work. BUT those stacks can be "pinched" together when they are the same at that level. frbr:Manifestations are identified using message digests (MD5, SHA), while identifying frbr:Expressions requires some assumptions/interpreting the structure of the file to "canonicalize" into a "content digest". frbr:Work is completely abstract and requires "human assertion" based on (often) out-of-band information.

[[frbr:mccusker2012parallel]]
is the landing page for the “Parallel Identities” journal article that introduces FRIR, its [pdf](http://tw.rpi.edu/media/2012/02/07/d641/EX_ISSI-2011-09-0138.R1_McCusker.pdf) is available.

[IPAW paper](https://github.com/timrdf/DataFAQs/blob/master/doc/papers/mccusker2012ipaw.pdf) came after that, should cover same material but shorter and might have some more recent thoughts:


Implementations:
* [pcurl.sh](https://github.com/timrdf/csv2rdf4lod-automation/blob/master/bin/util/pcurl.sh)
* [pcurl.py](https://github.com/timrdf/csv2rdf4lod-automation/blob/master/bin/util/pcurl.py)

Capturing http://prefix.cc/htir during the HTTP request is part of the solution to remember the pingback URL when downloading a file, so that you can POST back a pointer to your derived downloaded file (as demonstrated in the [Walking into the Future](https://github.com/timrdf/prizms/wiki/Publication:-IPAW-2014) paper).

Jim's [thesis](https://search.proquest.com/docview/1725107824?pq-origsite=gscholar) adds in a better graph digest algorithm and digital signatures.