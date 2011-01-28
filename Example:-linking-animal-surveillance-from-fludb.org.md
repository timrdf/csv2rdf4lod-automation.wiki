The website [fludb.org](http://fludb.org) offers data about animal surveillance via a [search user interface](http://www.fludb.org/brc/influenza_surveillanceRecord_search.do?method=ShowCleanSearch&decorator=influenza). "Animal surveillance" involves going out, finding a bird, and swabbing it at "both ends."

provides a user's search interface to an Oracle RDBMS, but it does not allow for programmatic access. Although they allow manual download of the data, the references are limited in scope to their own dataset. This prevents more elaborate search and analysis of the data provided.

[[conversion:links_via]] describes the conversion enhancement used to assert owl:sameAs links from the states named within the animal surveillance dataset to states named in DBPedia, GeoNames, and GovTrack.

[[Aggregating subsets of converted datasets]] shows how to query for other datasets containing geonames:parentFeature.