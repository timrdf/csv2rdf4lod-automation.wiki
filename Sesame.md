I've used Sesame for 5+ years, but some recent (maven-based) changes lead me to jot down some notes...


* Jars named with "sdk" (e.g. [openrdf-sesame-2.7.9-sdk.tar.gz](http://sourceforge.net/projects/sesame/files/Sesame%202/2.7.9/)) include all lib dependencies.
* Peter Ansell set up a simple repo https://github.com/ansell/sesame-dependency-copy that will provide the lib dependencies with a single mvn command.