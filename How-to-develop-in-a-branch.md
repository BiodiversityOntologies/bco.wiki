Developing an ontology collaboratively can be a challenge when using Protegé as the Ontology editing tool, because every save of the ontology can rearrange the contents of the owl files, making it difficult to track the differences between commits. To overcome these challenges to some extent,  here are two basic recommendations.

1) limit the scope of changes to solve a particularly well-defined problem, and complete all of the necessary changes in a distinct branch

2) within the branch, commit the changes and push them to the branch on the Github repository as soon as you need them in an integrated whole.

## Development Workflow

1) Use the issue tracker (https://github.com/tucotuco/bco/issues) to create an issue describing the problem to be solved. The problem should be described as unambiguously as possible. One of the goals is to be able to complete and close the issue as easily as possible, so make the scope only as big and as complex as necessary to solve a tangible goal and not leave anything "broken".

2) Create a new branch to develop the solution to the issue. If you are working on something entirely new in the ontology it is usually best to create a new branch from the master branch. Name your branch in a way that makes it clear what the branch is trying to do, and with a name that is not already in use. For example, to develop the ontology to add the concept of location, you might do that with the following commands:

```bash
git checkout master
git pull origin master
git checkout -b feature/location
```

The first command makes the master branch the currently active one locally. The second command insures that you have the latest version of the master branch locally from the Github repository. The third command creates a new branch called feature/location in which all changes to your local files will be made.

3) Determine which files you will need to edit to resolve the current issue. This will always include the bco.owl file, but sometimes it may also include one or more of the imported files. If you will not make any changes in the imported files, you do not need to do this step and you can go to step 4).

For any imported files that you will edit, you must change the URL references in import statements in bco.owl to point to your branch rather than to the master branch. Otherwise you will not see any of your changes in the imported files after pushing them to the repository in your branch. For example, suppose you will need to make a change to the imported file dwctype.owl for your branch called feature/location. Edit bco.owl and change the import from

```bash
owl:imports <https://raw.githubusercontent.com/tucotuco/bco/master/src/ontology/dwctype.owl> ,
```

to 

```bash
owl:imports <https://raw.githubusercontent.com/tucotuco/bco/feature/location/src/ontology/dwctype.owl> ,
```

As it turns out, dwctypes.owl also has repository URL references in it, and these too need to be changed while working in your branch. Basically, substitute the name of your branch for all occurrences of the reference to the master branch. In the specific case of dwctype.owl, this must be done in the following two lines:

from 

```bash
@base https://raw.githubusercontent.com/tucotuco/bco/master/src/ontology/dwctype.owl .
```

to 

```bash
@base https://raw.githubusercontent.com/tucotuco/bco/feature/location/src/ontology/dwctype.owl .
```

and from 

```bash
https://raw.githubusercontent.com/tucotuco/bco/master/src/ontology/dwctype.owl rdf:type owl:Ontology ;
```

to

```bash
https://raw.githubusercontent.com/tucotuco/bco/feature/location/src/ontology/dwctype.owl rdf:type owl:Ontology ;
```

Save these changes and close the ontology in Protegé.

3a) Make your first commit and push it to your new branch. This commit will only include the changes to the imported file locations so that you will see all of the changes whenever opening and editing the ontology. Do the following:

```bash
git commit -a -m "Changed URL references to use the current development branch."
git push origin feature/location
```

The first command locks the changes in a single package and makes the comment "Changed URL references to use the current development branch" about the nature of those changes. The second command sends the changes to the repository under the branch feature/location. On Github the new branch should appear on the lists the main repository page (https://github.com/tucotuco/bco) and the commit should appear on the list of commits after selecting the branch to which you just pushed the commit.

These changes can also be made in Protege. Open bco.owl, make sure you have the correct ontology selected (using the drop-down menu at the very top of the page), and then editing the ontology IRI.

3b) **Important:** Changes to imported files will not appear in the ontology until they are committed and pushed to the repository. Make all changes to the imported files first, save them, commit them, and push them to the repository before editing the bco.owl file. If while editing bco.owl you find that you need to make a change to an imported file, save bco.owl first, then edit the imported file, save it, commit the changes, and push them. Then reopen bco.owl.

4) Make changes to bco.owl. It is a good idea, when a given functionality is implemented, to save the bco.owl file and make a commit with a clear description of what was achieved with that change.  This makes review as easy as possible, as the limited changes tend to keep the amount of code differences to review to a minimum for a given change. Otherwise it can be quite difficult to understand the changes. If working with imported files, be sure to take into account step 3b, otherwise, push the changes to Github whenever you want someone to review the work.

5) When the issue is putatively solved, commit and push any final changes. In Github, go to your branch and create a pull request. In the pull request, or in a comment after creating it, summarize what you did. In the issue that described the issue you were trying to solve, make a comment with a reference to the page containing the pull request, saying that the issue was addressed there. Ideally, someone other than you should review your work, merge the pull request, and close the original issue or issues.

6) After the merge to master is complete, if any paths were changed for step 3), the one who did the merge should pull these changes from master with

```bash
git checkout master
git pull origin master
```

then change the paths back to point to the master branch. For the example given above in 3), edit bco.owl and change the import from

```bash
owl:imports <https://raw.githubusercontent.com/tucotuco/bco/feature/location/src/ontology/dwctype.owl> ,
```

to 

```bash
owl:imports <https://raw.githubusercontent.com/tucotuco/bco/master/src/ontology/dwctype.owl> ,
```

...and in dwctype.owl, change the following two lines:

from 

```bash
@base https://raw.githubusercontent.com/tucotuco/bco/feature/location/src/ontology/dwctype.owl .
```

to 

```bash
@base https://raw.githubusercontent.com/tucotuco/bco/master/src/ontology/dwctype.owl .
```

and from 

```bash
https://raw.githubusercontent.com/tucotuco/bco/feature/location/src/ontology/dwctype.owl rdf:type owl:Ontology
```

to

```bash
https://raw.githubusercontent.com/tucotuco/bco/master/src/ontology/dwctype.owl rdf:type owl:Ontology ;
;
```

By documenting the changes in the issue, the commits, and in the pull request with comments, interested parties watching the repository will be informed of the changes as they happen.