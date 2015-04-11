## Prepare release candidate
1. Use GitHub to make a milestone for the release. Add the milestone to any issues that must be finished before the release.

2. When you think the ontology is ready to be released, contact the BCO editors and ask them to review it. (Need to make a page for release review criteria).

3. See the [internal review page] (https://github.com/tucotuco/bco/wiki/Ontology-internal-review-best-practices) for review criteria.

## Construct release folder using OORT
(NOTE: This is subject to change, as OWLTools is under revision. Also, much of this can and should be automated.)

1. Install OWLTools. Follow the instructions on the [OWLTools wiki] (https://github.com/owlcollab/owltools/wiki/Install-OWLTools). 

1.a. If you want to build it yourself, you will first need to install Maven and make sure the Maven directory is in your PATH. Note that Maven only works with Java 1.7 or higher, so you may need to set JAVA_HOME using something like export JAVA_HOME=/Library/Java/JavaVirtualMachines/jdk1.8.0_40.jdk/Contents/Home. Do this before building OWLTools. Beware that currently (4/2015) there is a maven bug so it does not build with java 1.8 (1.7 is fine), but this may be remedied in the near future.

1.b. You can download the jars, but you will still have to move them, place them in $PATH, and possibly add execute permissions. The instructions on https://github.com/owlcollab/owltools/wiki/Install-OWLTools are not sufficient for running OORT. You will also need to download "ontology-release-runner" and "owltools-oort-all.jar" from Jenkins, and place them in /bin and (maybe) add permissions. Then you can type "ontology-release-runner -h" to get help on running OORT.

2. TBD

### Using OORT as a GUI. 
1. Go to http://build.berkeleybop.org/userContent/owltools/ and download:
  owltools (wrapper shell script)
  owltools-runner-all.jar (jar)
  ontology-release-runner
  owltools-oort-all.jar
Place them in /bin or similar and add execute permission.

2. Go to /bin and type './ontology-release-runner-gui' to open the GUI and force a release (you should be able to do this from wherever, but I haven't gotten it working yet).

3. Under Inputs/Outputs, select (from within the bco/src/ontology folder on your github repository):
bco.owl

For Folder, select $home/OORT/bco

3. Under Advanced choose:
Options: Make original, Check and Repair Annotation Cardinalities, 
Ontology Checks: all but Cycle Checks and alternate identify signature check
Write Formats: OWL
Reasoner: HermiT

4. Click Make Release. This will lead to a series of checks, which are displayed in the Log. If the ontology fails some of the checks, go back and fix them before a release. One check it will fail is the specification of equivalent classes (e.g., dwc:MaterialSample equivalent to obi:specimen), but we want those.

5. Once the equivalent classes are the only errors, you can force the release. Quite OORT and reopen it by typing "./ontology-release-runner-gui --force". Follow the same instructions as above to make a release.

6. Navigate to the folder where the release was saved ($home/OORT/bco/releases/$date). Open up bco.owl and bco-non-classified.owl and make sure they are okay

7. Merge files in bco.owl:
Open the release version of bco.owl.
Under refractor, choose Merge ontologies...
Select annotations.owl, bfo-classes-minimal.owl, bfo_bco_imports, dwcterms, obi_bco_imports, ontology-metadata.owl, and core.owl (everything except bco).
Select "merge into an existing ontology"
Select bco
Click finish.
Delete (x-out) all of the imported ontologies.
(This isn't really the right way, as all of the comments and creators and stuff from all of the ontologies get pushed into BCO, which is not really what we want. I'm sure there is a better way, but will have to figure that out for the next release. I think it can be done with OwlTools)
Save as bco-merged.owl
On the Active ontology tab, delete all the axioms from other ontologies.
Edit the bco comment to remove the bit about being an editors version.
Save.

##Move the release into github
1. Move the following directory/files into the github repository under releases:
$date/
  bco-merged.owl renamed back to bco.owl
  bco-non-classified.owl
  catalog-v001.xml

2. Use git add to add the dated release folder. Commit new files and push.

3. make a directory in the dated folder called imports

4. Edit the import files so they are based on purls. (This should be automated in the future.)

a. open bfo_bco_imports.owl (from the src/ontology directory)

b. add a version IRI of the form: http://purl.obolibrary.org/obo/bco/releases/$date/bfo_bco_imports.owl

c. save under releases/$date. Appears that it needs to be in OWL for the purl to work, although I am not sure if that is what is really the problem.

d. close the file and re-open it. This gets it into the catalog file.

e. Add the new file in git. Commit and push (should commit both new file and catalog). Make sure that is opens from the purl http://purl.obolibrary.org/obo/bco/releases/2015-04-10/bfo_bco_imports.owl. This will may work in Protege 5.

d. Repeat the above steps for dwcterms.owl and obi_bco_imorts.owl

5. Change imports in bco-non-classified.owl to point to purls.

a. open bco-non-classified.owl and delete (x out) the imports for bfo_bco_imorts.owl, dwcterms.owl, and obi_bco_imorts.owl.

b. Add a new direct import from a document on the web: http://purl.obolibrary.org/obo/bco/releases/2015-04-10/bfo_bco_imports.owl. Repeat for http://purl.obolibrary.org/obo/bco/releases/2015-04-10/dwcterms.owl and http://purl.obolibrary.org/obo/bco/releases/2015-04-10/obi_bco_imports.owl.

c. save, close, re-open, commit, push

Sometimes there are problems getting this to work because of the catalog file. These can generally be solved by closing the files and re-opening before commit, then checking to make sure that the catalog file has changed too. If all else fails, delete the catalog, reopen the ontology, and push the new catalog.

d. check imports by opening bco-non-classified from http://purl.obolibrary.org/obo/bco/2015-04-10/bco-non-classified.owl

## Update PURLS
See [wiki page for PURL maintenance] (https://github.com/tucotuco/bco/wiki/How-to-maintain-PURLs).

### In Purl.org:

2) For a release file, 'Set Type of PURL' to 'Simple redirection to a target URL (302)'

Set the Target URL to the absolute URL of the file.

Example: http://bco.googlecode.com/git/releases/2014-05-27/bco.owl
