DRAFT - subject to change

This is a list of QA checks that should be done before every release (and probably more often).

##Import files
1. Check that import files (e.g., obi_bco_imports.owl) are pulling from the latest version of the source ontology. To do this, use OntoFox (http://ontofox.hegroup.org/) to rerun any import ontology scripts. Any hand edits to import files should be listed as comments in the Ontofox import script (in docs).

In the future we may want to look at Jenkins for automating the imports to current version. 

2. IRIs of import files should follow the formula "http://purl.obolibrary.org/obo/bco/xxx_bco_imports.owl"
