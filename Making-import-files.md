This was previously done using Ontofox, then it was done using robot (http://robot.obolibrary.org/extract). Now imports are created using the Ontology Development Tool Kit ([ODK](https://github.com/INCATools/ontology-development-kit)). 

Each ontology that you want to import from must be specified in the makefile.

Terms to be imported from each ontology are in /bco/src/ontology/imports, e.g., /bco/src/ontology/imports 

Import files for edit version are stored under /bco/src/ontology/imports.

Running `make prepare_release` checks for newer versions of the import source ontologies and stores them locally, then creates new import files (unless you have specified otherwise in your makefile).

TODO: Figure out if you can just make imports without making a release.


