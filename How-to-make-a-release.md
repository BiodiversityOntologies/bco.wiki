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
bfo_bco_imports.owl
dwcterms.owl
obi_bco_imports.owl

Be sure bco.owl is first. Order of the others doesn't matter.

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
(SECTION UNDER CONSTRUCTION. DON'T FOLLOW THIS!)
Open the release version of bco.owl.
Under refractor, choose Merge ontologies...
Select everything except bfo_bco_imports, dwcterms, and obi_bco_imports
Select "merge into an existing ontology"
Select bco
Click finish.
(This isn't really the right way, as all of the comments and creators and stuff from all of the ontologies get pushed into BCO, which is not really what we want. I'm sure there is a better way, but will have to figure that out for the next release.)
Delete (x-out) all of the imported ontologies.
THIS DOES SOMETHING WEIRD TO THE OBJECT PROPERTIES!
Save as bco-merged.owl
On the Active ontology tab, delete all the axioms from other ontologies.
Edit the bco comment to remove the bit about being an editors version.
Save.


##Finalize release in github
1.Copy the release folder into the bco github directory. 


From BCO, Refactor - Merge ontologies - select all ontologies except BCO to merge into existing ontology. Save.

Merge all imports into bco.owl (pre-reasoned, pre-classified)

Also release a non-classified version, which is similar to the editors' version



### In ontology files:

Make sure all of the paths are consistent for a persistent immutable release.

Change Ontology IRI to point to the non-release IRI (e.g., 

Change Ontology Version IRI to point to the release IRI (e.g., 

Change Ontology Prefixes in tab next to Ontology Imports and change if necessary


## Update PURLS
See [wiki page for PURL maintenance] (https://github.com/tucotuco/bco/wiki/How-to-maintain-PURLs).

### In Purl.org:

2) For a release file, 'Set Type of PURL' to 'Simple redirection to a target URL (302)'

Set the Target URL to the absolute URL of the file.

Example: http://bco.googlecode.com/git/releases/2014-05-27/bco.owl
