This is a placeholder for documentation on best practices for making a release of BCO. See https://github.com/tucotuco/bco/issues/7.


## Prepare release candidate
1. Use GitHub to make a milestone for the release. Add the milestone to any issues that must be finished before the release.

2. When you think the ontology is ready to be released, contact the BCO editors and ask them to review it. (Need to make a page for release review criteria).

2.  Standard within obo foundry - and it is also a best practice for BCO - is to assure that the imports into BCO are the latest/up-to-date. To do this, use OntoFox (http://ontofox.hegroup.org/) to rerun any import ontology scripts. Any hand edits to import files should be listed as comments in the Ontofox import script (in docs).

In the future we may want to look at Jenkins for automating the imports to current version. 

## Construct release folder
(NOTE: This is subject to change, as OWLTools is under revision.)

1. You will need to install OORT for this step. Follow the instructions on the [OWLTools] (https://github.com/owlcollab/owltools) home page. For this you will first need to install Maven and make sure the Maven directory is in your PATH. Note that Maven only works with Java 1.7 or higher, so you may need to set JAVA_HOME using something like export JAVA_HOME=/Library/Java/JavaVirtualMachines/jdk1.8.0_40.jdk/Contents/Home. Do this before building OWLTools.


Run OBO Ontology Release Tool (OORT) to create a new release folder to hold the release using the date pattern yyyy-mm-dd.

Save generated release folder to bco directory

Remove unneeded files. 

From BCO, Refactor - Merge ontologies - select all ontologies except BCO to merge into existing ontology. Save.

Merge all imports into bco.owl (pre-reasoned, pre-classified)

Also release a non-classified version, which is similar to the editors' version



### In ontology files:

Make sure all of the paths are consistent for a persistent immutable release.

Change Ontology IRI to point to the non-release IRI (e.g., 

Change Ontology Version IRI to point to the release IRI (e.g., 

Change Ontology Prefixes in tab next to Ontology Imports and change if necessary


## Update PURLS
See also wiki page for PURL maintenance.

### In Purl.org:

Log in

Select PURLs tab

Choose action - Search for a PURL

Enter Maintainer IDs 'bcomaintainers'

Click Search

Find PURL on the results list

Click on the modify record icon next to the PURL or choice


1) For a partial redirect for a directory, 'Set Type of PURL' to 'Partial-redirect PURL'

Set the Target URL to the base URL for the partial redirect.

Example: https://raw.githubusercontent.com/tucotuco/bco/master/

2) For a release file, 'Set Type of PURL' to 'Simple redirection to a target URL (302)'

Set the Target URL to the absolute URL of the file.

Example: http://bco.googlecode.com/git/releases/2014-05-27/bco.owl
