This is a placeholder for documentation on best practices for making a release of BCO. See https://github.com/tucotuco/bco/issues/7.


## Prepare release candidate
1. Use GitHub to make a milestone for the release. Add the milestone to any issues that must be finished before the release.

2. When you think the ontology is ready to be released, contact the BCO editors and ask them to review it. (Need to make a page for release review criteria).

3. See the [internal review page] (https://github.com/tucotuco/bco/wiki/Ontology-internal-review-best-practices) for review criteria.

## Construct release folder using OORT
(NOTE: This is subject to change, as OWLTools is under revision.)

1. Install OWLTools. Follow the instructions on the [OWLTools wiki] (https://github.com/owlcollab/owltools/wiki/Install-OWLTools). 

1.a. If you want to build it yourself, you will first need to install Maven and make sure the Maven directory is in your PATH. Note that Maven only works with Java 1.7 or higher, so you may need to set JAVA_HOME using something like export JAVA_HOME=/Library/Java/JavaVirtualMachines/jdk1.8.0_40.jdk/Contents/Home. Do this before building OWLTools. Beware that currently (4/2015) there is a maven bug so it does not build with java 1.8 (1.7 is fine), but this may be remedied in the near future.

1.b. You can download the jars, but you will still have to move them, place them in $PATH, and possibly add execute permissions. The instructions on https://github.com/owlcollab/owltools/wiki/Install-OWLTools are not sufficient for running OORT. You will also need to download "ontology-release-runner" and "owltools-oort-all.jar" from Jenkins, and place them in /bin and (maybe) add permissions. Then you can type "ontology-release-runner -h" to get help on running OORT.

2. 

### Alternate instructions for using OORT as a GUI. 
Not sure if the GUI is still available. The wiki page for instructions on Github does not exist yet (4/2015).
 
1. Open the Ontology Release Tool (OORT) GUI. Under Inputs/Outputs, select (from within the bco/src/ontology folder on your desktop):
bco.owl
dwcterms.owl
obi_bco_imports.owl
For Folder, select $home/OORT/bco/releases

3. Under Advanced choose:
Options: Make original, Check and Repair Annotation Cardinalities, 
Ontology Checks: all but Cycle Checks
Write Formats: OWL
Reasoner: HermiT

4. Click Make Release. This will lead to a series of checks, which are displayed in the Log. If the ontology fails some of the checks, go back and fix them before a release. One check it will fail is the specification of equivalent classes (e.g., dwc:MaterialSample equivalent to obi:specimen), but we want those. 

5. If the equivalent classes are the only errors, you can force the release, but I cannot find a check box to do this in the GUI, or instructions on how to do it in the command line version.


##Finalize release in github
1.Copy the release folder into the bco github directory.

2. Merge files:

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
