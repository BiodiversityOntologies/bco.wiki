#Maintaining BCO PURLS - for BCO curators only

### Introduction

The first rule of PURLs: Do not delete a PURL.

The second rule of PURLs: Do not delete a PURL.

Seriously. Once you delete (or "tombstone" in PURL parlance) a PURL, we cannot get it back, no matter how nicely you ask, so please do not delete them.


### BCO PURLS

BCO PURLs are specified in a [YAML file] (https://github.com/OBOFoundry/purl.obolibrary.org/blob/master/config/bco.yml) on the [OBO Library Purl Repository] (https://github.com/OBOFoundry/purl.obolibrary.org).

#### Update PURLs
At each release, edit https://github.com/OBOFoundry/purl.obolibrary.org/blob/master/config/bco.yml:

1. Update the owl product to new URL
2. Update the exact entry for bco-non-classified
3. Add a new prefix for new release 

# Old instructions
PURLS are now handled directly by OBO Foundry instead of purl.org. See instructions [here] (https://github.com/OBOFoundry/purl.obolibrary.org). 

The text below is maintained in case we need to do any work in purl.org again.

## Change Maintainers in PURL.org:
1. log in
2. Select GROUPs tab
3. Choose action - Modify an existing group
4. GroupID - 'bcomaintainers'
5. Click on the Modify record icon
6. Add to (or remove from) the Maintainer IDs list
7. Click okay, and changes are saved (it is not that obvious that something has changed).

You must be a member of the BCO PURL user group to modify the BCO PURLS in purl.org. Current group members are R. Walls, J. Wieczorek, and R. Guralnick. In the event that all BCO maintainers are incapacitated, there should be a member of the OBO Foundry Technical working group who can edit the PURLS and give permission to a new maintainer.



