```
#   Copyright 2012 Timothy Lebo
#
#   Licensed under the Apache License, Version 2.0 (the "License");
#   you may not use this file except in compliance with the License.
#   You may obtain a copy of the License at
#
#       http://www.apache.org/licenses/LICENSE-2.0
#
#   Unless required by applicable law or agreed to in writing, software
#   distributed under the License is distributed on an "AS IS" BASIS,
#   WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
#   See the License for the specific language governing permissions and
#   limitations under the License.
```

In its __simplest form__, csv2rdf4lod is a quick and easy way to produce an RDF encoding of data available in Comma-Separated-Values (CSV). 

In its __advanced form__, csv2rdf4lod is a custom reasoner tailored for some heavy-duty data integration. Although csv2rdf4lod can handle tabular data from well-structured RDBMS dumps, its _forte_ is in handling "messier" tabular data created manually or using less rigorous information modeling strategies -- perfect for handling real data that evolved ''in the wild''.

__In either case__, csv2rdf4lod is designed to aggregate and integrate multiple versions of multiple datasets of multiple source organizations in an incremental and backward-compatible way. -- [Tim Lebo](http://tw.rpi.edu/instances/TimLebo)


<center>''Where to go from here?''</center>
[conversion:Enhancement](https://github.com/timrdf/csv2rdf4lod-automation/wiki/conversion:Enhancement) is the most frequently used page for those up and running with csv2rdf4lod. It lists the enhancements that the converter recognizes, along with the beginning and end states of the RDF produced when performing the enhancement. It even cites datasets that benefited from the enhancements, so you can go check out the results ''in the wild''. (BTW, the enhancements are encoded in RDF using our conversion [vocabulary](http://purl.org/twc/vocab/conversion/), effortlessly decoupling them from the specific converter implementation and enabling cool things like querying for datasets according to how they were enhanced.)

<center>''But first!''</center>

Before getting to the point of making consistent, approachable, explicitly connected, integrated, ''[linked](http://www.w3.org/DesignIssues/LinkedData)'', ontology-ready, and provenance-captured semantic web instance data, you'll need to get started by [[Installing csv2rdf4lod automation]] on your favorite unix flavor. Apologies to those non-unix folks out there, but our initial focus was on the capability. We're looking for suggestions and mockups for a GUI that can effectively convey what the converter to do, but we haven't yet found anything that we are happy with. We're also looking for help to set up a RESTful service to expose the converter's capability (::nudge:: ::nudge::).

<center>''Too much, too quick?''</center>

If you're not quite ready to dig in, you can listen in on how csv2rdf4lod was used in a variety of [[Real-World Examples]]. There's our results from a Mashathon held in Washington DC in August 2010, where three of us grad student types helped two dozen federal government types grouped into a few teams to develop a mashup in less than two working days. Skipping a handful in between, our latest example comes from another group in the EPA trying to index third party environmental reports.


<center>''Go explore!''</center>

For more, see the list of [wiki pages](https://github.com/timrdf/csv2rdf4lod-automation/wiki/_pages) on github. Although some of it is terse and fragmented, it will be the go-to place for me to synthesize all of the materials I've made over the past year while working on this toolset. It should give you a hint as to what is available and what is coming down the pipeline. Also, feel free to shoot me questions or make suggestions! One of my URIs is <http://tw.rpi.edu/instances/TimLebo> and you can find my email by following your nose. Or check out the [[Publications]] and [[Presentations]].

<center>
<table>
<tr>

<td>
<img src="https://github.com/timrdf/csv2rdf4lod-automation/raw/master/doc/images/csv2rdf4lod.png" alt="csv2rdf4lod logo" width="70%"/>
</td>

<td>
<img src="http://qrcode.kaywa.com/img.php?s=8&d=https%3A%2F%2Fgithub.com%2Ftimrdf%2Fcsv2rdf4lod-automation%2Fwiki" alt="qrcode linking to csv2rdf4lod's github"/>
<center><p>QR Code for this page.</p></center>
</td>

</tr>
</table>
</center>
