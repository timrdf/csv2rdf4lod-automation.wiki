Certain [[directory conventions]] are used to consistently organize data that are collected and converted. Data are organized by the source organization, the dataset name, and the version of the dataset. The names of the directories correspond to the identifiers of the source, organization, and version.

To reinforce the use of the [[directory conventions]], the scripts in [csv2rdf4lod-automation](https://github.com/timrdf/csv2rdf4lod-automation/wiki) expect this structure when they execute.

We'll use an example from LOGD that moved [data-worldbank-org/world-development-index/](https://scm.escience.rpi.edu/svn/public/logd-csv2rdf4lod/data/source/data-worldbank-org/world-development-index/) to [worldbank-org/world-development-indicators/](https://scm.escience.rpi.edu/svn/public/logd-csv2rdf4lod/data/source/worldbank-org/world-development-indicators/) (because `data-` [should not be part of the source identifier](https://github.com/timrdf/csv2rdf4lod-automation/wiki/Conversion-process-phase:-name) and "index" should have been "indicators").

### Step 1: Move/Rename the directory

Be sure to move/rename via version control (if you are using it).

From the [data root](csv2rdf4lod automation data root) `whatever-you-want/source/`,

```
svn mv data-worldbank-org/world-development-index worldbank-org/world-development-indicators
```