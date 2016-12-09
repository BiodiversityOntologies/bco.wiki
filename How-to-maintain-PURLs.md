#Maintaining BCO PURLS - for BCO curators only

### Introduction

The first rule of PURLs: Do not delete a PURL.

The second rule of PURLs: Do not delete a PURL.

Seriously. Once you delete (or "tombstone" in PURL parlance) a PURL, we cannot get it back, no matter how nicely you ask, so please do not delete them.

You must be a member of the BCO PURL user group to modify the BCO PURLS. Current group members are R. Walls, J. Wieczorek, and R. Guralnick. In the event that all BCO maintainers are incapacitated, there should be a member of the OBO Foundry Technical working group who can edit the PURLS and give permission to a new maintainer.

### Help
[OBO Foundry PURL Guide](http://code.google.com/p/obo-foundry-operations-committee/wiki/PURLGuide?ts=1381185021&updated=PURLGuide )

[PURL.org Help](http://purl.org/docs/help.html)

### BCO PURLS

| *PURL* | *Redirects to* | 
| ------ | -------------- |
| http://purl.obolibrary.org/obo/bco.owl | most current release: https://raw.githubusercontent.com/tucotuco/bco/master/releases/[current_release_date as yyyy-mm-dd]/bco.owl |
| http://purl.obolibrary.org/obo/bco/bco-non-classified.owl | most current release of non-reasoned, non-merged ontology: http://purl.obolibrary.org/obo/bco/releases/[current_date]/bco-non-classified.owl |
| http://purl.obolibrary.org/obo/BCO_0000036 (for any non-deprecated term) | http://www.ontobee.org/browser/rdf.php?o=BCO&iri=http://purl.obolibrary.org/obo/BCO_0000036 |
| http://purl.obolibrary.org/obo/bco/ | https://github.com/tucotuco/bco (partial redirect to the BCO Github repository) |

Because of the partial redirect, a URI such as http://purl.obolibrary.org/obo/bco/releases/2013-10-01/bco.owl will automatically redirect to http://bco.googlecode.com/git/releases/2013-10-01/bco.owl, so we don't need to create new PURLS for each file at each release. *However*, the simple PURLs (http://purl.obolibrary.org/obo/bco.owl, http://purl.obolibrary.org/obo/bco/bco-non-classified.owl, and any others we might create in the future) do need to be updated with each release.

For term IRIs, we have a partial redirect set up:

/obo/bco/about/ redirects to http://www.ontobee.org/browser/rdf.php?o=BCO&iri=http://purl.obolibrary.org/obo/



# Old instructions
PURLS are now handled directly by OBO Foundry instead of purl.org. See instructions [here] (https://github.com/OBOFoundry/purl.obolibrary.org)

## Change Maintainers in PURL.org:
1. log in
2. Select GROUPs tab
3. Choose action - Modify an existing group
4. GroupID - 'bcomaintainers'
5. Click on the Modify record icon
6. Add to (or remove from) the Maintainer IDs list
7. Click okay, and changes are saved (it is not that obvious that something has changed).




