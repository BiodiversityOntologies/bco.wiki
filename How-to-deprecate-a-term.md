**Important:** Do not delete terms (entities). The preferred method to deprecate a term that is no longer needed is given below:

1) Select the term. Select the Class Annotations tab. Add the Annotation `deprecated` with Type `boolean` and value `true` (type true into the value text box without any quotes). This should put a strikethough on the name of the entity anywhere that it appears.

2) Add an Annotation. Select the Annotation `has obsolescence reason`. Select the Entity IRI tab, select the Individuals tab and choose `failed exploratory term` or some other reason, if more appropriate. 

3) If there is an Annotation for `has curation status`, remove it.

4) If the Entity is Equivalent To anything, remove the equivalency axioms.

5) If the Entity is a SubClass Of anything, remove the subclass axioms.

6) Add SubClass Of `Obsolete Class`. This will move the Entity to the list under the Entity `Obsolete Class`.

7) Change the primary label from `$classname` to `obsolete $classname`.
