Replaces old methods, available at https://github.com/BiodiversityOntologies/bco/wiki/Former-release-process.

Active changes to BCO are now made at in an editor's version available at src/ontology/bco-edit.owl. 

## Prepare release candidate
1. Use GitHub to make a milestone for the release. Add the milestone to any issues that must be finished before the release.

2. When you think the ontology is ready to be released, make a release candidate by saving a copy of bco-edit.owl as bco.owl in the src/ontology folder.


3. contact the BCO editors and ask them to review it.

4. See the [internal review page] (https://github.com/tucotuco/bco/wiki/Ontology-internal-review-best-practices) for review criteria.

## Construct release folder using OORT
(NOTE: This is subject to change, as OWLTools is under revision. Also, much of this can and should be automated.)

### Install OWLTools and OORT. 

* Go to http://build.berkeleybop.org/userContent/owltools/ and download:
    owltools (wrapper shell script)
    owltools-runner-all.jar (jar)
    owltools-oort-all.jar
    ontology-release-runner
    ontology-release-runner-gui
    * If you want to build it yourself, you will first need to install Maven and make sure the Maven directory is in your PATH. Note that Maven only works with Java 1.7 or higher, so you may need to set JAVA_HOME using something like export JAVA_HOME=/Library/Java/JavaVirtualMachines/jdk1.8.0_40.jdk/Contents/Home. Do this before building OWLTools. Beware that currently (4/2015) there is a maven bug so it does not build with java 1.8 (1.7 is fine), but this may be remedied in the near future.
* Move the downloaded items to /usr/local/bin or some place of your choice that is in your PATH.  
* Add execute permissions to all by typing something like:
    chmod +rwx ontology-release-runner*
    chmod +rwx owltools* 

* Go to /bin and type './ontology-release-runner-gui' to open the GUI and make a release (you should be able to do this from wherever, but I haven't gotten it working yet).

### Build the release

* Under Inputs/Outputs, select (from within the bco/src/ontology folder on your local copy of the GitHub repository): bco-edit.owl

For Folder, select $home/OORT/bco

* Under Advanced choose:

Options: Make original, Check and Repair Annotation Cardinalities, 

Ontology Checks: all but Cycle Checks and alternate identify signature check

Write Formats: OWL

Reasoner: HermiT

* Click Make Release. This will lead to a series of checks, which are displayed in the Log. If the ontology fails some of the checks, go back and fix them before a release. One check it will fail is the specification of equivalent classes (e.g., dwc:MaterialSample equivalent to obi:specimen), but we want those.

* Once the equivalent classes are the only errors, you can force the release. Quit OORT and reopen it by typing "./ontology-release-runner-gui --force". Follow the same instructions as above to make a release.

* Navigate to the folder where the release was saved ($home/OORT/bco/. Open up bco.owl and bco-non-classified.owl and make sure they are okay

* Save bco.owl in the main repo src/ontology/bco.owl, replacing what is there. This is the inferred version of bco without any merges.

* Save bco-non-classified.owl in the main repo home folder, replacing what is there. This is the non-classified version of bco without any merges that is saved as part of the release tag.

* Merge files in bco.owl:
  * Open the src/ontology/bco.owl.
  * Under refractor, choose Merge ontologies...
  * Select annotations.owl, bfo-classes-minimal.owl, bfo_bco_imports, dwcterms, obi_bco_imports, ontology-metadata.owl, pco_bco_imports.owl and core.owl (everything except bco).
  * Select "merge into an existing ontology"
  * Select bco
  * Click finish.
  * Delete (x-out) all of the imported ontologies.
(This isn't really the right way, as all of the comments and creators and stuff from all of the ontologies get pushed into BCO, which is not really what we want. I'm sure there is a better way, but will have to figure that out for the next release. I think it can be done with OwlTools)
  * On the Active ontology tab, delete the axioms from other ontologies.
  * Save in home folder of repo as bco.owl. This will be the main ontology file for the release.
  * Edit the bco comment to remove the bit about being an editors version.
  * Save.
  * Commit new files and push.

##Update IRIs of import files
* Edit the import files IRIs in the release version of bco-non-classified so they are based on purls. (This should be automated in the future.) The IRIs will need to be changed back to the raw form after the release tag is made, for editing to work properly, if there are any changes to the import file. 
* Need to update the following files, but only if the import file has changed since the last release:
    * bfo_bco_imports.owl
    * dwcterms.owl
    * obi_bco_imports.owl
    * pco_bco_imports.owl
(ro import file is no longer used)
* For each ontology above, follow these steps:
    * open pco_bco_imports.owl (from the src/ontology directory)
    * add and IRI of the form: http://purl.obolibrary.org/obo/bco/imports/pco_bco_import.owl
    * and a version IRI of the form: http://purl.obolibrary.org/obo/bco/2016-12-14/imports/pco_bco_import.owl
    * save file in bco/imports/.
    * close file and reopen.
* Commit and push (should commit both files and catalog in the import directory). 

* Change imports in bco-non-classified.owl to point to purls.
  * Open bco/bco-non-classified.owl and delete (x out) the imports for any import files that are not already pointing to a purl (for now, obi and pco imports - won't need to do these next time)
  * Add a new direct import from a document on the web of the form: http://purl.obolibrary.org/obo/bco/imports/pco_bco_imports.owl. 
 
  * save, close, re-open, commit, push. Sometimes there are problems getting this to work because of the catalog file. These can generally be solved by closing the files and re-opening before commit, then checking to make sure that the catalog file has changed too. If all else fails, delete the catalog, reopen the ontology, and push the new catalog.

* the import files in bco-non-classified may not work properly until after the PURLs are updated.

## Update PURLS
See [wiki page for PURL maintenance] (https://github.com/BiodiversityOntologies/bco/wiki/How-to-maintain-PURLs).

- prefix: /imports/
  replacement: https://raw.githubusercontent.com/BiodiversityOntologies/bco/2016-12-14/imports/


